# クラス概要
多重継承の使い方については記述していません...  
他にも書いてないことあるかも。

## 1. TL;DR
コード全容

```python
import random


class Robot:
    """
    Robotクラス
    """
    def __init__(self, name, master_name):
        """
        初期化メソッド
        """
        # アトリビュート
        self.name = name
        self.master_name = master_name
        self.product_name = 'Python Robot'

    def introduction(self):
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))
        print('製品名: {}'.format(self.product_name))


class Humanoid(Robot):
    """
    Robotクラスを継承したHumanoid(ヒューマノイド)クラス
    """
    def __init__(self, name, master_name):
        """
        スーパークラスの__init__メソッドをオーバーライド
        """
        super().__init__(name, master_name)
        self.product_name = 'ヒューマノイド'

    def introduction(self):
        """
        スーパークラスのintroductionメソッドをオーバーライド
        """
        print(
            'はじめまして。私は{}の{}です。{}さん、これからよろしくお願いします。'
            .format(self.product_name, self.master_name, self.name))
```

## 2. クラスとは
### 2.1 クラスに関係のある単語
#### オブジェクト
**オブジェクト**(object)とは、アトリビュートとメソッドを持つデータです。  
数値や文字列といったデータを持っているだけではなく、
データに対して実行される典型的な関数(メソッド)も持っています。  
また、Pythonでは全てのデータがオブジェクトです。

#### ネームスペース
**ネームスペース**(namespace;名前空間)とは、オブジェクトが所属する「場所」のことです。
Pythonの場合は、コードの中のどのような位置でそのオブジェクトが最初に定義されたかによって、
所属するネームスペースが決まります。  
例えば、`turtle.Pen`の`Pen`は、`turtle`というモジュールの名前空間の中にあります。

#### スコープ
**スコープ**(scope;範囲)とは、コード上でオブジェクトが有効になる範囲のことを言います。
例えば`turtle.Pen`は呼び出せますが、単に`Pen`とだけすると呼び出すことができません。

#### クラス
**クラス**(class;型)とは、オブジェクトを作るための設計図のことです。

#### インスタンス
**インスタンス**(instance)とは、
<ruby>クラス<rt>設計図</rt></ruby>を基に作ったオブジェクトのことです。  
クラスもインスタンスです。

#### アトリビュート
**アトリビュート**(attribute;属性)とは、インスタンスに属する変数のような仕組みです。
Pythonでは`instance_name.attribute_name`のように、
インスタンスからドット(`.`)で区切って記述できるものは全てアトリビュートとして扱われます。

#### メソッド
**メソッド**(method)とは、オブジェクトが持っている関数のことです。
メソッドもアトリビュートなので`object_name.method_name()`として呼び出すことができます。  

#### 継承
**継承**(inheritance;インヘリタンス)とは、
あるクラスをひな型(スーパクラス)にして別のクラス(サブクラス)を作ることです。  
スーパークラスのアトリビュートはサブクラスにそのまま受け継がれます。

#### スーパークラス
**スーパークラス**(super class;親クラス)とは、ひな型(継承元)となるクラスのことです。  
ベースクラス(base class;基底クラス)とも呼ばれます。

#### サブクラス
**サブクラス**(sub class;子クラス)とは、スーパークラスを基にして作られたクラスのことです。  
デライブドクラス(derived class;派生クラス)とも呼ばれます。

#### オーバーライド
**オーバーライド**(override;上書き)とは、
クラスの継承時にスーパークラスから受け継がれたメソッドをサブクラスで改めて定義することです。

#### 多重継承
**多重継承**(multiple inheritance;マルチプルインヘリタンス)とは、
複数のスーパクラスを持ったサブクラスを作ることです。  

### 2.2 クラスを使う利点
- オブジェクトの大量生産が楽になる
- クラスの中の細かい動きを知らなくても使える


## 3. 実際の使い方
この章では、`Robot(ロボット)`クラスを改造しながら進めていきます。

### 3.1 クラスを作る
まずは、最低限の機能を持った`Robot`クラスを作ってみましょう。
```python
class Robot:
    pass
```
これだけでクラスを作ることができます。  
`pass`は何もしないという意味です。

### 3.2 インスタンス化する
上で作った`Robot`クラスを使って、自分のロボットを作ってみます。
```python
class Robot:
    pass

my_robot = Robot()
```
これで`Robot`クラスをインスタンス化できました。

### 3.3 クラスにアトリビュートを与える
このままでは`my_robot`は何もすることができません。
色々なことをさせるためにアトリビュートを与えましょう。  
まず、ロボットには呼び出すための名前`name`と、持ち主の名前`master_name`が必要ですね。  
また、その情報をロボットから聞き出す必要があります。
```python
class Robot:
    def introduction(self):
        """
        ロボットから情報を聞き出すためのメソッド
        """
        # メソッドの中でアトリビュートを呼び出すときは `self.attribute_name` とする
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))

my_robot = Robot()
# 作ったロボットに名前を付ける
my_robot.name = 'アルファ'
print(my_robot.name)
# => アルファ
my_robot.name = 'アキラ'
my_robot.introduction()
# => 持ち主の名前: アキラ
# => ロボットの名前: アルファ
```
ロボットに名前と持ち主の名前を設定することができ、
その情報を聞き出すためのメソッドの設定もできました。

この時注意しなければならないのが下のコードのような動きです。
```python
print(my_robot.master_name)
# => アルファ
print(master_name)
# => NameError: name 'master_name' is not defined
print(my_robot.not_exist)
# => AttributeError: 'Robot' object has no attribute 'not_exist'
```
`my_robot`というインスタンスには`master_name`というアトリビュートを設定したので、
`my_robot.master_name`とすると呼び出すことができます。
ですが、単に`master_name`とした時には呼び出すことができずに、
`NameError`(名前がグローバル領域に存在しません)が発生してしまいます。  
また、`my_robot`にも`Robot`にも存在しない`not_exist`を呼びだそうとすると、
`AttributeError`(アトリビュートが存在しません)が発生してしまいます。

### 3.4 インスタンスの初期化
ロボットに製品名を付けましょう(ASIM○とか、Pepp○rとか...)。  
また、ロボットの名前や持ち主の名前は、インスタンスを作った時に同時に付けることができます。
```python
class Robot:
    def __init__(self, name, master_name):
        """
        初期化メソッド
        """
        # インスタンス化した時に、ロボットと持ち主の名前をアトリビュートとして登録する
        self.name = name
        self.master_name = master_name
        self.product_name = 'Python Robot'

    def introduction(self):
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))
        print('製品名: {}'.format(self.product_name))

my_robot = Robot('アルファ', 'アキラ')
my_robot.introduction()
# => 持ち主の名前: アキラ
# => ロボットの名前: アルファ
# => 製品名: Python Robot
```

### 3.5 オブジェクトの大量生産
```python
class Robot:
    def __init__(self, name, master_name):
        self.name = name
        self.master_name = master_name
        self.product_name = 'Python Robot'

    def introduction(self):
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))
        print('製品名: {}'.format(self.product_name))

# ロボットの名前リスト
robot_name_list = ('アルファ', 'ベータ', 'ガンマ', 'デルタ', 'イータ')

# ロボットを沢山作る(内包表記覚えてるかな...)
robot_list = [Robot(robot_name, 'アキラ') for robot_name in robot_name_list]
# 作ったロボットの情報を表示させる
for robot in robot_list:
    robot.introduction()
```

### 3.6 クラスを継承する
`Robot`クラスを継承して`Humanoid`クラスを作りましょう。  
`Humanoid`クラスは、`Robot`クラスと同じく、名前と持ち主の名前が必要ですが、
`Robot`クラスを継承したことによって同様の機能を持っています。

```python
class Robot:
    def __init__(self, name, master_name):
        self.name = name
        self.master_name = master_name
        self.product_name = 'Python Robot'

    def introduction(self):
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))
        print('製品名: {}'.format(self.product_name))


class Humanoid(Robot):
    """
    Robotクラスを継承したHumanoid(アンドロイド)クラス
    """
    pass

android = Humanoid('アルファ', 'アキラ')
android.introduction()
# => 持ち主の名前: アキラ
# => ロボットの名前: アルファ
# => 製品名: Python Robot
```
`Humanoid`クラスができました！  
`Robot`クラスを継承しているので、名前、持ち主の名前、製品名と自己紹介メソッドが引き継がれています。

### 3.7 オーバーライド
`Humanoid`とは、人間のようなものという意味なので、人間のような動きをするようにしたいですね？  
なので、自己紹介メソッドを変更しましょう。  
また、製品名が`Python Robot`なのも微妙なので、`ヒューマノイド`に変更しましょう。

```python
class Robot:
    def __init__(self, name, master_name):
        self.name = name
        self.master_name = master_name
        self.product_name = 'Python Robot'

    def introduction(self):
        print('持ち主の名前: {}'.format(self.master_name))
        print('ロボットの名前: {}'.format(self.name))
        print('製品名: {}'.format(self.product_name))


class Humanoid(Robot):
    def __init__(self, name, master_name):
        """
        スーパークラスの__init__メソッドをオーバーライド
        """
        super().__init__(name, master_name)
        self.product_name = 'ヒューマノイド'

    def introduction(self):
        """
        スーパークラスのintroductionメソッドをオーバーライド
        """
        print(
            'はじめまして。私は{}の{}です。{}さん、これからよろしくお願いします。'
            .format(self.product_name, self.master_name, self.name))

android = Humanoid('アルファ', 'アキラ')
android.introduction()
# => はじめまして。私はヒューマノイドのアルファです。アキラさん、これからよろしくお願いします。
```
オーバーライドできました！  
これで、クラスについての主な機能は一通り説明しました。

## 4 おわりに
このように、クラスには様々な機能があり、オブジェクト指向言語にとってとても重要な役割を果たしています。  
頑張って覚えていきましょう...！

## 4 参考文献
1. 柴田 淳(2012) 『みんなのPython 第3版』SB クリエイティブ
1. Python Software Foundation「4. 実行モデル — Python 3.5.2 ドキュメント」  
  <<http://docs.python.jp/3/reference/executionmodel.html>>
1. Python Software Foundation 「9. クラス — Python 3.5.2 ドキュメント」  
  <<http://docs.python.jp/3/tutorial/classes.html>>
1. Special Thanks ... 講師陣&友人K
