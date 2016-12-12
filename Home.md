MessagePassing.js は、メッセージを受け取る Object(Subscriber) を登録する仕組みと、Subscriber に対してメッセージを送信する仕組みを提供します。

MessagePassing によく似た仕組みとして Observer パターンや Pub/Sub パターンなどが存在します。

## 密結合と疎結合

システムを構成する部品同士が複雑に絡み合い固着した状態が **密結合** です。  
反対に、各部品が互いをそれほど意識せずフレキシブルに機能する状態が **疎結合** です。

システムがある程度の規模になる事が想定される場合は、予め疎結合を実現する仕組みを導入することでシステムのスケールアップが簡単になります。

## 密結合なシステムから疎結合なシステムへ

密結合のシステムを図式するとマンガの集中線のような状態になります(中心部から多数の線が走る状態になります)。
部品と部品が互いに結合しているため、時間の経過と共にさらに複雑化し当然メンテナンスも難しくなります。

強結合なシステムを疎結合にしていくためには、以下の2点を改善します。

1. メソッドを直接呼び出している部分をメッセージの送信で代用する(メソッド・コールからメッセージへ)
2. オブジェクトが互いの存在を強く意識せずに済む状態にする(インスタンスの参照からメッセージの投げ合いによるゆるい連携へ)

このような設計の変更を行うことで、フレキシブルで部品の入れ替えが可能な"疎"の状態を作る事ができます。

## 郵便配達の流れを模倣したAPIセット

MessagePassing.js は郵便配達の流れを模倣したAPIセットで構成されています。

郵便配達では以下のワークフローが発生します。

2. 最初に郵便局に住所を登録します
3. 宛先が書かれたメッセージを用意し、メッセージを送ります
4. メッセージが個人の郵便受けに届きます。必要に応じて返信メッセージを送り返す事もできます

このフローを MessagePassing.js で実現するとこのようになります。

1. 郵便局に受取人(Subscriber)の住所を登録します
    - [MessagePassing#register](MessagePassing#messagepassingprototyperegister) で受取人を登録します
    - Subscriber には郵便受け(inbox メソッド)が実装されている必要があります
2. 宛先が書かれたメッセージを用意しメッセージを送ります
    - [MessagePassing#to](MessagePassing#messagepassingprototypeto) で宛先が書かれた Message Object を用意します
    - [MessagePassing#send](MessagePassing#messagepassingprototypesend) や [MessagePassing#post](MessagePassing#messagepassingprototypepost) で Message Object を送ります
3. メッセージが個人の郵便受けに届きます。必要に応じて返信メッセージを送り返す事もできます
    - Subscriber#inbox に Message Object が届きます
    - Message のコピーを同時に複数の宛先に届ける事ができます
    - inbox の戻り値を受け取り、メッセージの送信元に返す事ができます

```js
// まずは、Subscriber(メッセージを受け取るオブジェクト)を用意します
// Subscriber には inbox メソッドを持つ Object か Class のインスタンスを指定します

// Subscriber Object
var A = {
    inbox: function(selector, arg1, arg2) { // 3. Message Object(selector:Hello)が個人の郵便受けに届きます
        return selector + " World";         //    戻り値は "Hello World" です
    }
};

// Subscriber Class
class B {
    inbox(selector, arg1, arg2) {           // 3. Message Object(selector:Hello)が個人の郵便受けに届きます
        return selector + " World";         //    戻り値は "Hello World" です
    }
}

var b = new B();

var mp = new MessagePassing();              // 1. MessagePassing のインスタンスを作成し...
mp.register(A, "Hello");                    //    Subscriber A, B を登録します。
mp.register(b, "Hello");                    //    A と B には selector:Hello が指定された
                                            //    Message Object を受け取る能力がある事を表明します

var msg = mp.to(A, b);                      // 2. 宛先(A, B)が書かれたメッセージを用意し...
var result = msg.send("Hello");             //    Message Object(selector:Hello)を送ります

                                            // 3. 戻り値を取り出します
result.length === 2 // -> true              //    result には A.inbox() と B.inbox() の戻り値が格納されています
result[ 0        ]  // -> "Hello World"     //    添字を使い戻り値を呼び出し順に取り出す事ができます
result[ 1        ]  // -> "Hello World"
result[ mp.id(A) ]  // -> "Hello World"     //    mp.id(...) を使い名前付きで戻り値を取り出す事もできます
result[ mp.id(b) ]  // -> "Hello World"
```


## MessagePassing Features

MessagePassing.js には 以下の機能があります

- メッセージを使ったゆるい規約に基づいてシステムを後から拡張できます
    - Subscriber の状態をあまり意識せず、とりあえずメッセージを投げられます
    - Subscriber が存在しなくなっている場合はメッセージは届かず、エラーにもなりません
    - Subscriber は受け取るメッセージを selector を使って限定(フィルタリング)できます
- 同期, 非同期でメッセージを簡単に投げられ、結果を受け取る事ができます
    - メッセージと共に任意の数の引数を渡すことができます
- メッセージの Broadcast, Multicast, Unicast ができます

以下の機能は存在しません。

- Subscriber のグループ化やトピックといった機能はありません
- メッセージのキュー(Queue)はありません

