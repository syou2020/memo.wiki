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

str.strip()
re.sub('[!#]','','sasdf!ksjdf#dd')
カリー化：引数の部分適用
from functools import partial
def add_n(x,y):
    return x+y
add_five=partial(add_n,5)	
add_five(7)

ジェネレータは新しいイテレータを生成する方法です。first time not return value,イテレータを生成するだけです。
ジェネレータ式：(exp for val in collection)
リスト内包表記：[exp for val in collection]

import itertools

sys.getdefaultencoding()

numpy :Numerical Python

numpyの文字列は固定長のため、警告なしに切り捨てられる可能性あること
astypeを呼び出す際、必ず新規ndarrayが生成されること
pythyonのリストとndarrayの相違点の最初のポイントは、スライスが元のndarrayのビューであり、コピーではないという点です。スライスへの変更は元のndarrayに反映されます。
明示copy:arr[:5].copy()
インデックス指定してスライスする場合、次元ndimが下がったものになります。
ブールインデックス参照とファンシーインデックス参照で抽出したデータは元ndarrayのコピーである
ファンシーインデックス：arr[[1,2,4]]、indexの配列を指定して参照
arr=np.arange(12).reshape(3,4)
arr[[1,2],[1,2]]=array([ 5, 10])
arr[[1,2]][:,[1,2]]=array([[ 5,  6],[ 9, 10]])

転置行列arr.transpose(),arr.T,arr.swapaxes(1,2)はviewである
ユニバーサル関数：ndarayの全て要素へ関数適用：
単項ufun：sin,cos等
二項ufun:mod,add等
np.where(arr>0,arr,0)
np.max min argmax argmin sum mean std var  cumsum cumprod
np.dot(x,y) = x @ y (python3.5から)
argmaxは最大値のうち、一番若いインデックスを戻します。

数値計算：numpy scipy
分析：scikit-learn,statsmodels
可視化:matplotlib
整理：pandas


Series：{index:values}
index:rename不可、reset可,sort可(reindexと同じ)
isnull,notnull

dataframe:table
series:1coloum table
df['column']:viewである、copyではない
df.column形式の場合、column補完可能
df.index
df.reindex:新しobject生成
df.drop(index名またはcolumn名、axis,inplace)
pandasスライスのstopが含まれる、numpy,pythonと違い
df.loc[index名,column名],スライス可
df.iloc[index位置,column位置]:スライス可
df.at
df.iat
df.get_value
df.set_value
dfまたはseries：按照index和column名来结合，再计算结果，没有对应index或colum的补NaN
df.rdiv(5)==5/df
df和series默认行方向计算，也可指定axis
df.apply(f,axis=0),一列一列でｆ(x)
df.apply(f,axis=1),一行一行でｆ(x)
df.applymap(f),全て要素でｆ(x)
df.sort_index(axis,ascending)
df.sort_values(by=[列名、列名、])

---------------------------------------------
pd.read_csv(filepath,nrow):only read nrow
pd.read_csv(filepath,chunksize):one time read chunksize rows
dates=pd.date_range("1/1/2000",periods=7)
ts=pd.Series(np.arange(7), index=dates)

基本のcsv.reader(f,dialect)
header, values=lines[0],lines[1:]
data_dict={h:v for h,v in zip(header,zip(*values))}

基本のjson.loads(strobj),json.dumps(obj)
df=pd.read_json(f)
df.to_json():按列出力
df.to_json(orient='record'):按行出力

pd.read_html(f)
lxml.objectify.parse(open(f)).getroot()

HDF5:階層型データ、ディクショナリー
I/Oバウントの時、大幅に加速できる
stror=pd.HDFStore('fielname.h5')
store['key']=df
df.to_hdf
df.read_hdf

excel
xlsx=pd.ExcelFile(fpath)
df=pd.read_excel(xlsx, 'sheet')
writer=pd.ExcelWriter(fpath)
df.to_excel(writer, 'sheetn')
writer.save()

import request
response=request.get(url)
data=response.json()

database
import sqla1chemy as sqla
db=sqla.create_engine("sqlite:///mydb.sqlite")
df=pd.read_csv(sql, db)

●データクリーニング
■欠損値
df.dropna(axis,how='all|any')
df.fillna(values,method,axis)
df.isnull
df.notnull

■重複値
df.duplicated(subset)
df.drop_duplicates(subset,keep='first|last')

■変換
df['column'].str.lower()
df['column'].map(fun|values):column列作主表，column列为结合条件进行结合
df.replace({前：後,})

indexのlabelの変換
df.index.map(fun)
df.rename(index={}|fun,columns={}|fun)
df.rename(index=str.lower,columns=str.title,axis,copy, replace)

■離散化とbining(按段分类)
cats=pd.cut(ages,bins,labels)
cats.codes
cats.categories
pd.value_counts(cats)

bin的划分方式 ：个数维度，数值维度
数值维度平均4等分pd.cut(ages,4)
个数维度平均4等分pd.qcut(ages,4)
数值维度自定义的bins:[18,25,30,35]:pd.qcut(ages,bins)

■外れ値の検出と除去
df[cond]:返回view，shape不变，cond为false的位置为NaN，df[cond]=5,只会给True的位置设置值
series[cond]:只返回为True的view

</pre>