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




