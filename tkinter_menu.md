# Tkinterのメニューをそれなりに解説してみる

## はじめに
ここではひとつのソースコードを分解して解説しています。  
ひとまとめにしたコードは[Source](#source)に書いてあります。  

Menuの引数は沢山あって書ききれないので、一部のみ紹介とします。  
その他は[参考資料1](http://effbot.org/tkinterbook/menu.htm#Tkinter.Menu.config-method "参考資料1")の**optionsを見てください。

また、tkinterのMenuには[Command](#command)(普通のメニュー), [Cascade](#cascade)(サブメニュー), [CheckButton](#checkbutton), [RadioButton](#radiobutton), [Separator](#separator)(区切り)の5種類があります。  
それぞれ、[add_]を接頭辞にしたメソッドで作る(ex: add_command)。  
[add_]のメソッドの引数は、ほとんどがMenuの引数と同じだが一部違います。  
こちらも一部のみ紹介とします。  
その他は[参考資料1](http://effbot.org/tkinterbook/menu.htm#Tkinter.Menu.add-method "参考資料1")の**optionsを見てください。

## 準備
BooleanVar, DoubleVar, IntVar, StringVarの4種類があるが、このコードではBooleanVarとIntVarを使う。

```python
from tkinter import Tk, Menu
from tkinter import BooleanVar, IntVar

# 挙動確認用関数
def debug_menu_command(s):
    return lambda: print(s)
```

## メニューを作る
```python
root = Tk()
menu_root = Menu(root)
root.config(menu=menu_root)
root.mainloop()
```

### Command
- label: メニューに表示される名前
- command: メニューを選択した時に実行したい関数
- under: ラベルの文字に下線を追加する(0が1文字目)  
    Altキーを押しながら下線がついたキーを押すことでメニューを選択できる

```python
menu_root.add_command(label='Command',
                      command=debug_menu_command('Command'),
                      under=0)
menu_root.add_command(label='Exit', command=root.quit, under=0)
```

### Cascade
- tearoff: 剥ぎ取り線の表示。default:True  
    Trueだとメニューを別ウィンドウに出来る

```python
cascade = Menu(menu_root, tearoff=False)
menu_root.add_cascade(label='Cascade', menu=cascade, under=1)
```

### CheckButton
CheckButtonは、ウィンドウウィジェットのCheckButtonとほぼ同じと考えて構わないと思います。

```python
cb1 = BooleanVar()
cb2 = BooleanVar()
check_buttons = Menu(cascade)
check_buttons.add_checkbutton(label='CheckButton1', variable=cb1,
                              command=debug_menu_command('CheckButton1'),
                              background='yellow', under=11)
check_buttons.add_checkbutton(label='CheckButton2', variable=cb2,
                              command=debug_menu_command('CheckButton2'),
                              under=11)
cascade.add_cascade(label='Check_Buttons', menu=check_buttons, under=0)
```

### Separator
メニューに区切りが表示される

```python
cascade.add_separator
```

### RadioButton
RadioButtonは、ウィンドウウィジェットのRadioButtonとほぼ同じと考えて構わないと思います。

```python
rb = IntVar()
radio_buttons = Menu(cascade)
radio_buttons.add_radiobutton(label='RadioButton1', variable=rb, value=1,
                              command=debug_menu_command('RadioButton1'),
                              background='green', under=11)
radio_buttons.add_radiobutton(label='RadioButton2', variable=rb, value=2,
                              command=debug_menu_command('RadioButton2'),
                              under=11)
cascade.add_cascade(label='Radio_Buttons', menu=radio_buttons, under=0)
```

## Source
ソース全体です。

```python
from tkinter import Tk, Menu
from tkinter import BooleanVar, IntVar


# 挙動確認用関数
def debug_menu_command(s):
    return lambda: print(s)

root = Tk()
menu_root = Menu(root)

# Command
menu_root.add_command(label='Command',
                      command=debug_menu_command('Command'),
                      under=0)
menu_root.add_command(label='Exit', command=root.quit, under=0)

# Cascade
cascade = Menu(menu_root)
menu_root.add_cascade(label='Cascade', menu=cascade, under=1)

# CheckButton
cb1 = BooleanVar()
cb2 = BooleanVar()
check_buttons = Menu(cascade, tearoff=True)
check_buttons.add_checkbutton(label='CheckButton1', variable=cb1,
                              command=debug_menu_command('CheckButton1'),
                              background='yellow', under=11)
check_buttons.add_checkbutton(label='CheckButton2', variable=cb2,
                              command=debug_menu_command('CheckButton2'),
                              under=11)
cascade.add_cascade(label='Check_Buttons', menu=check_buttons, under=0)

# Separator
cascade.add_separator

# RadioButton
rb = IntVar()
radio_buttons = Menu(cascade, tearoff=True)
radio_buttons.add_radiobutton(label='RadioButton1', variable=rb,
                              command=debug_menu_command('RadioButton1'),
                              background='green', under=11)
radio_buttons.add_radiobutton(label='RadioButton2', variable=rb,
                              command=debug_menu_command('RadioButton2'),
                              under=11)
cascade.add_cascade(label='Radio_Buttons', menu=radio_buttons, under=0)

# メニューを表示する
root.config(menu=menu_root)
root.mainloop()
```

## 参考資料
1. Fredrik Lundh 「The Python Tkinter Menu Widget」  
  <<http://effbot.org/tkinterbook/menu.htm>> (参照: 2016/09/24)
1. M.Hiroi 「お気楽 Python/Tkinter 入門」  
  <<http://www.geocities.jp/m_hiroi/light/pytk02.html>> (参照: 2016/09/24)
