notebook:https://github.com/wesm/pydata-book
データ：http://wesmckinney.com/
<pre>
ジャーゴンjargon
munging,wrangling
pythonインタプリタ-＞Ipython shell->Jupyter notebook(カーネル：ipython)

ipythonタブ補完の探索範囲：ファイルシステム、モジュール、オブジェクト、利用中名前空間

%run *.py (稼働する名前空間：空、cmdと同じような空間、インポート無し、変数定義もなし)
%runでスクリプトを実行すると、そのスクリプトで定義したあらゆる変数に、後から参照可能
%run -i で、それまでの名前空間にスクリプトからアクセスできる

%load *.py 
%paste クリップボートのコードを実行
%cpaste　クリップボート内容確認した後、実行

マジックコマンド
%xxxxxx
%xxxxxx? マジックコマンドoptionを表示

同名コマンドがない場合、%省略可
例：%pwd,pwd
foo=%pwd
%automagic
%magic:magicコマンド一覧
%quickref：ipython ref
%matplotlib inline
%matplotlib notebook



イントロスペクション(objectの一般情報)：object? or ?object　or help(object)
??object:可能であればソースコードも表示する
名前空間探索を呼び出す機能：np.*lin*?
np.linalg
np.linspace
</pre>

■python
a='700'

reflaction
getattr,setattr,hasattr
getattr(a,'split')

ダックタイピング
どんなattrあるのか？
In [26]: a.*code*?
a.decode
a.encode

tupleの集合計算
('a','b') + ('c','d') =>('a','b','c','d') 
('a','b') * 4 =>('a','b','a','b','a','b','a','b',) 
a,b=b,a
a,b,*_=1,2,3,4,5

listの連結：extend>+の性能
二分探索とソートされたリストの管理：bisect
zip関数：return Generator,要素数は最も短いシーケンスの要素数
zip化されたシーケンスを再zipすると：行列変換になる
reversed:return Generator
set,集合計算、
union=|
intersection=&
difference=-
両方含まれない：symmetric_difference=^

setの内包表記：{exp for val in conllection if cond},set(map(fun,collection))


