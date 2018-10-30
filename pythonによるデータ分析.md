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

np.random.shuffle(arr)と同じ機能の
df.iloc[np.random.permutation(len(df))]
df.take[np.random.permutation(len(df))]

非復元抽出
df.sample(n=3)：ランダムに3行抽出
抽出したデータ重複可能の場合
df.sample(n=x,replace=True)

one hot値生成、
arr=['c','d','a']
pd.get_dummies(arr)
   a  c  d
0  0  1  0
1  0  0  1
2  1  0  0

pd.get_dummies(arr, prefix='key')
   key_a  key_c  key_d
0      0      1      0
1      0      0      1
2      1      0      0

表示変数やダミー変数の計算
movies['gen'][:2]
gen={y for x in movies['gen'].str.split('|') for y in x}
dummies=pd.DataFrame(np.zeros((len(movies),len(gen))), columns=gen)
for i, x in enumerate(movies['gen']):
    dummies.iloc[i,dummies.columns.get_indexer(x.split('|'))]=1
	
pd.get_dummies(pd.cut(series,bins))	

文字列
分割
val="skkd:mmm:dd"
a=[x.strip() for x in val.split(":")]
連結
"*".join(a)
部分文字列検索
"dd" in val
val.index("dd")
val.find("dd")
val.count("d")
val.replace("dd", "ff")
val.startwith,endwith
val.ljust(width,fillchar)
val.rjust(width,fillchar)

正規表見
パターンマッチング,文字列置換、文字列分割
import re
text="a  bin test  re"
regex=re.compiler("\s+")
re.split("\s+", text)
regex.split(text) //こちは早い、ＣＰＵサイクルを減らす

regex.findall(text)
regex.search(text) 最初にマッチした１つだけを戻る
regex.match(text) textの先頭にマッチしたかを戻る
regex.sub(replacval,text)
raw とエスケープ
r'c:\x'と 'c:\\x'は同じ意味

pattern=r'[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}'
pattern_group=r'([A-Z0-9._%+-]+)@([A-Z0-9.-]+)\.([A-Z]{2,4})'
regex.sub(r'username: \1, domain: \2, suffix: \3',text)
regex.subn(r'username: \1, domain: \2, suffix: \3',text):最初にマッチしたＮ個をsub

pandas　NaN値時、飛ばしてerrorにならないように series.strから文字列メソッドを呼び
series.str.findall ,match, replace

階層型インデックス
group baseの操作、部分集合に便利
df2=df.set_index([列名,])
df2.reset_index()

indexの順序変換
df.swaplevel()
df.sort_index(level=n)

#group by lever
df.sum(level='name',axis)

表连接
pd.merge(left, right, how='inner', on=None, left_on=None, right_on=None, left_index=False, right_index=False, sort=False, suffixes=('_x', '_y'), copy=True, indicator=False, validate=None)
indexを结合列とする
pd.merge(left, right, left_on=['key1','key2'], right_index=True) 
インスタンスメソッドjoinもindexを结合列とする
df1.join(others, on=None, how='left', lsuffix='', rsuffix='', sort=False)

連結concate,axis=0(defalt),行方向堆叠，行数确定，相同列名放在同一列
連結concate,axis=1        ,列方向堆叠，列数确定，相同行名放在同一行
pd.concat(objs, axis=0, join='outer', join_axes=None, ignore_index=False, keys=None, levels=None, names=None, verify_integrity=False, copy=True)

df1のNaNをdf2の同じindexのnot NaNを使って補完
dfa.combine_first(df2)

---------------------------
縦持ち：类似-个对象的多个属性放在多行中保存
横持ち：类似-个对象的多个属性放在多列中保存

df.stack(level=-1, dropna=True):列名ー＞行のvalue(每一行中嵌套N个行，这个N行value为列名转过来的)、欠損値を削除
df.unstack(level=-1, fill_value=None)：行のvalueー＞列名(每一列中嵌套N个列，这个列名为行のvalue转过来的)、欠損値をNaNで補完

縦持ち-＞横持ちへのピボット
pivot(index=None, columns=None, values=None)
下記２つ方法の結果は同じ
df.pivot('列名１','列名2') ：'列名2'のvalueー＞列名
df.set_index(['列名１','列名2']).unstack('列名2')：'列名2'のvalueー＞列名

横持ち-＞縦持ちへのピボット
pd.melt(frame, id_vars=None, value_vars=None, var_name=None, value_name='value', col_level=None)
pivotが１つの列を新たなdataframeの複数の列へと分解するのに対して、pandas.meltは複数の列を1つ列へとマージする。
-----------------------------------------

notebook:%matplotlib notebook
ipython:%matplotlib 
可視化概念：
fig=plt.figure()
ax1=fig.add_subplot(2,2,1)
ax2=fig.add_subplot(2,2,2)
ax3=fig.add_subplot(2,2,3)
plt.plot()#只会把表画在最后一个ax3上，
ax1のインスタンスメソッドを呼ぶと、在ax1上绘图

plt.subplots(nrows=1, ncols=1, sharex=False, sharey=False, squeeze=True, subplot_kw=None, gridspec_kw=None, **fig_kw)
#一个大图，六个小图
fig, axes = plt.subplots(2,3)

#小图的空白设置
subplots_adjust(left=None, bottom=None, right=None, top=None,wspace=None, hspace=None)

plot(linestyle,color,marker)
plt.xlim(),
plt.xticks(),
plt.xticklabels()


#分组统计频率
pd.crosstab()
各行の合計が1になるように
df.div(df.sum(1),axis=0)
df.plot.bar()
import seaborn as sns
sns.barplot()

ヒストグラムは値の頻度を離散データとして、各データポイントは等間隔に置かれた個々のビンに分けて入れられ、各ビンの中のデータポイントの数がプロットされます。
sns.distplot
sns.regplot
sns.pairplot
sns.factorplot

他の可視化ツール
Bokeh,Plotly

-----------------------------------------

for (k1,k2), group in df.groupby(['key1','key2'])
pieces=dict(list(df.groupby('key1')))
df.groupby(df.dtypes, axis=1)

ディクショナリーやシリーズのグループ化
列方向，多列分为一组
mapping={'col1':'red','col3':'red','col3':'red','col4':'blue','col5':'blue'}
df.groupby(mapping,axis=1)
関数はkeyとする
df.groupby([mapping,len],axis=1)
インデックス階層によるgroupby
df.groupby(level='名',axis=1).count()
#分位数
df.groupby('key').quantile(0.9)

自分定義した集約関数の利用はgrouped.aggに渡します。
def peak_to_peak(arr)
    arr.max()-arr.min()
grouped.agg(peak_to_peak)	

＃
grouped.apply(lambda x:...)

１列または複数列に対して、複数の関数を同時に使って集約
grouped.agg(['mean','sum','std',peak_to_peak]) ：結果の列名＝＝関数名
grouped.agg([('foo', 'mean'),('bar',np.std)]) :結果の列名＝＝'foo','bar'

複数の列に対して、それぞれ異なる関数を適用
grouped.agg({'列名a':np.max,'列名2':'sum'})
grouped.agg({'列名a':[np.max,'min','mean'],'列名2':'sum'})

group后，按列x排序，取前N条记录
def top(df, n=5, column='列名Ｘ')
	return df.sort_values(by=column)[-n:]

top(df)
df1.groupby('X').apply(top)
df1.groupby('X').apply(top,n=2,column='Y')
df.groupby(by=None, axis=0, level=None, as_index=True, sort=True, group_keys=True, squeeze=False, **kwargs)

#分位点とビン分析
frame = pd.DataFrame({'data1': np.random.randn(1000),
                      'data2': np.random.randn(1000)})
quartiles = pd.cut(frame.data1, 4)
def get_stats(group):
    return {'min': group.min(), 'max': group.max(),
            'count': group.count(), 'mean': group.mean()}
grouped = frame.data2.groupby(quartiles)
grouped.apply(get_stats).unstack()

#groupby(index and column).apply(aggfunc)の結果とほぼ同じ、只是column的所在位置不一样
df.pivot_table(values=None, index=None, columns=None, aggfunc='mean', fill_value=None, margins=False, dropna=True, margins_name='All')

#groupby(df.colum1 and df.colum2).apply(count)の結果とほぼ同じ、只是column的所在位置不一样
pd.crosstab(df.colum1,df.colum2)

-----------------------------------------
from datetime import datetime,date,time,timedelta,tzinfo
datetime ->str 
str(datetime)
datetime.strftime

str -> datetime
datetime.strptime
from dateutil.parser import parse
parse(str)
pd.to_datetime()

時系列のindexは、時間でデータで抽出,viewを返す、コピーではない
ts['1/6/2011', '1/11/2011']
ts.truncate()

index重複あるか
df.index.is_unique
pd.date_range(start=None, end=None, periods=None, freq='D', tz=None, normalize=False, name=None, closed=None, **kwargs)
pd.period_range(start=None, end=None, periods=None, freq='D', name=None)

#数据往前移动
ts.shift(-2)

#数据往后移动
ts.shift(2)

#indexと数据、往后移动
ts.shift(2, freq='M')

#timezone
ts.tz_localize
ts.tz_convert

timestampから期間への変換（とその逆）
ts.to_period
ts.to_timestamp

再サンプリングとは時系列をある頻度から別の頻度に変換すること
高い頻度のデータを集約して低い頻度のデータにすることをダウンサンプリング、逆はアップサンプリング
#groupbyと似たＡＰＩ、loffsetはindexのoffset
df.resample(rule, how=None, axis=0, fill_method=None, closed=None, label=None, convention='start', kind=None, loffset=None, limit=None, base=0, on=None, level=None)

窓関数
df.rolling(期間範囲).apply(自定義関数)

pandas Category

Category:unique
将数据转为Category类型，用Category的code来代替数据值，缩小整体数据的容量
cat_s=df['key'].astype('category'),カテゴリ変数にすると、groupbyの演算は非常に高速にできます。
cat_s.cat.codes
# 往category中增加カテゴリ、不会影响原来的分类数据
cat_s.cat.set_categories(set([XXX]))
# one hot
pd.get_dummies(cat_s)

#apply と　transform
applyの結果のshape[0],つまり行数はgroupの件数と同じになる
transformの結果のshape[0],つまり行数はinputの件数と同じになる
transformに渡す関数はgroup関数の場合：group関数結果をgroup memberにbroadcast

# method chain： df2=df.assign(k=v).groupby('key').k.std()と同じ：
df2=df.copy()
df2['k'] = v
result=df2.groupby('key').k.std()

# sample
df=load_data()
df2=df[df['col2']<0]
df2['k']=df2['col1'] - df2['col1'].mean()
result=(load_data()
 [lambda x : x.col2 < 0]
 .assign(k=lambda x:x.col1-x.col1.meam())
 .groupby('key')
 .k.std())

# pipe
f.(df)とdf.pipe(f)は同じ
a=f(df,arg1=v1)
b=g(a,v2, arg3=v3)
c=h(b,v4, arg5=v5)

df.pipe(f, arg1=v1)
  .pipe(g, v2, arg3=v3)
  .pipe(h, v4, arg5=v5)

-----------------------------------------

json->dict
import json
records = [json.load(line) for line in open(path)]

record->filter
keys = [rec['key'] for rec in records if 'key' in rec]

#　1.
counts = defaultdict(int) # 初期値０にする、Keyなくでも０返す。
for x in arr:
   counts[x] += 1

# 2.
from collections import Counter
counts = Counter(arr)
counts.most_common(10)

# 3
def top_count(count_dict, n=10):
    value_key_pairs = [(count, tz) for  tz, count in count_dict.items()]
	value_key_pairs.sort()
	value_key_pairs[-n:]
# 4.pandas
frame = pd.DataFrame(records)
frame.info()
counts = frame['tz'].value_counts()
counts[:10]
# key無し
clean_tz=frame['tz'].fillna('Missing')
# value無し
clean_tz[clean_tz == ''] = 'Unknown'
counts = clean_tz.value_counts()
	
cframe = frame[frame.a.notnull]
cframe['os'] = np.where(cframe['a'].str.contains('Windows'), 'Windows', 'Not Windows')
agg_counts =cframe.groupby(['tz','os']).size().unstack().fillna(0)

# 按列合计的大小进行排序，返回新的Series
# indexerの１列目と2列目の間には関連はありません、1列目無視可、
indexer = agg_counts.sum(1).argsort()
agg_counts.take(indexer[-10:])
# 下記と同じ
agg_counts.sum(1).nlargest(10)


pd.options.display.max_rows = 10
data = pd.merge(pd.merge(ratings, users), movies)
mean_ratings = data.pivot_table('rating', index='title',  columns='gender', aggfunc='mean')
ratings_by_title = data.groupby('title').size()
active_titles = ratings_by_title.index(ratings_by_title >= 250)
mean_ratings.loc[active_titles]

数据分析研究类别：
元素集合关系论
集合的子集分类
元素，子集，总集的关系

1.各子集的个数，
2.子集占总集的百分比，排名

3.元素占子集的百分比，排名
4.元素占总体的百分比，排名


5.各子集的时间序列上的数据，上述1，2，3，4
6.各子集的时间序列上的数据的变化，上述1，2，3，4
7.各子集的时间序列上的数据的相关性，上述1，2，3，4




data=[{child.tag:child.pyval for elt in root.INDICATOR for child in elt.getchildren() if hasattr(child,'pyval')]
data=[{child.tag:child.pyval for elt in root.INDICATOR for child in elt.getchildren() if hasattr(child,'pyval')]


data2=[ {child.tag:child.pyva for child in elt.getchildren() if hasattr(child,'pyval')}for elt in root.INDICATOR]
data5=[ {child.tag:child.pyval for child in elt.getchildren() if child.tag not in skip_fields}for elt in root.INDICATOR]
data6=[ {child.tag:child.pyval for child in elt.getchildren() if child.tag not in skip_fields}for elt in root.INDICATOR]

        df_diff["diff"] = df_diff[['dx', 'dy', 'dz']].apply(lambda x: math.sqrt(x[0]*x[0] + x[1]*x[1]), axis=1)
        df_diff["id_piy"] = df_diff[['id', 'piy']].apply(lambda x: '{}_{}'.format(x[0], x[1]), axis=1)
        df_diff["id_pix"] = df_diff[['id', 'pix']].apply(lambda x: '{}_{}'.format(x[0], x[1]), axis=1)
        df_diff["id_no_yaw_pitch"]=df_info[['id', 'no', 'pix', 'piy']].apply(lambda x: '{}_{}_{}_{}'.format(x[0], x[1], x[2], x[3], ), axis=1)
        df_diff.groupby("id_pix").mean().to_csv(report_file_name + "_each_pix.csv")
        df_diff.groupby("id").mean().to_csv(report_file_name + "_each_id.csv")
        df_diff.groupby("id_no_yaw_pitch").mean().to_csv(report_file_name + "_each_id_no_yaw_pitch.csv")
        df_diff.sort_values(by=['id', 'diff']).to_csv(report_file_name + "_all.csv")
        df_diff.groupby("id_no_yaw_pitch").apply(lambda x :np.var(x, axis=0)).sort_values(by=['id']).to_csv(report_file_name + "_all_var.csv")


---------------------------------
pandas ,numpy,他のＬＩＢ
ndarrayは仲介役
df.value =>ndarray =>
pandasのdataframe.value

データラングリング、モデリング、データサイエンス

np.float64.mro
np.issubdtype
# order:C/F
np.reshape(arr,(4,3), order)

#平坦化:C/F
arr.ravel()
arr.flatten

# 配列積み重ね
np.r_ # row 方向,hstack
np.c_ # column 方向,vstack
split,hsplit,vsplit
# 指定位置repeat
arr.repeat([2,3],axis=0)

# arr整体copy，列方向2次，行方向3次，
np.tile(arr, (3,2))
np.tile(arr, 2)  == np.tile(arr, (1,2))

ufunc
arr=np.random.randn(5,5)
arr[::2].sort(1) # 0,2,4行排序
arr[:,:-1] < arr[:, 1:] # 每一行0到3列 和1到4列比较大小
np.logic_and.reduce(arr[:,:-1] < arr[:, 1:], axis=1) #以行单位是否已排序

np.add.reduce(arr) # sum 和
np.add.accumulate(arr) # cumsum 累和
np.add.reduceat(arr, [0,2,4]) # arr[0:2],arr[2:4],arr[4]のsum
arr=np.arange(3).repeat([1,2,2]) # [1,2,3]对应np.arange(3)的三个元素， 个数对不上时报错
arr2=np.arange(5)
np.multiply.outer(arr, arr2) # new shape(arr和arr2的所有组合) :arr.shape  + arr2.shape
np.subtract.outer(arr, arr2)

#ufunc ：自定义method
np.vectorize(method, otype)

arr.sort() :view
np.sort() :copy
np.argsort

np.lexsort((arr,arr2)):注意，优先度低的排在前面，
# 配列の一部分をソートする
# 配列内で最も小さい要素Ｋ個を取り出す
np.partition(arr, K)
arr.take(np.argpartition(arr, k))

ソート済みの配列内で要素を探索
arr.searchsorted([values],side='left|right')

data=np.floor(np.random.uniform(0, 10000, size=50))
bins=np.array([0,100,500,10000])
labels=bins.searchsorted(data)
pd.Series(data).groupby(labels).mean()

Numba:高速処理ため、pythonコードを機械語にコンパイルする
import numba as nb
nb.jit(method名)
@nb.jit
def mthod(x,y):
  .....
@nb.vectorize  
def mthod(x,y):
  .....
  
# メモリマップ
巨大フファイル内の配列全体をメモリに読み込まず、memmapをスライスすると、disk上のデータビューが返されます。
diskに書き出すにはflushを呼ぶ
np.memmap


--------------------------------------------------
ipython cmd:
_:直前に実行したもの出力
__：二つ前に実行したもの出力

_ix:セルＸの入力
_x:セルＸの出力

%reset:対話名前空間をクリア
%xdel: 特定オブジェクトへの参照を削除
%env
!cmd
output = !cmd args

# debug
# ipdb>のｃｍｄ
# s :step　in
# n :next step
# b 12:12行目：　breakpoint
# c: breakpoint まで実行
# !変数の値を表示
# q:debug終了：quit
# debug statement:再帰的に新しいdebugを起動
%run -d xx.py
ipdb> s
ipdb> b 12
ipdb> c

代码中设置set_trace():相当于breakpoint
debug(関数名、param):	启动调试环境，运行函数

%time 
%timeit

python -m cProfile xx.py
%run -p -s cumulative xx.py
# ipython
%run -p -s cumulative method1(A)
%prun -s cumulative method1(A) 
# notebookセルマジック
%%prun -s cumulative method1(A) 

#行ごとのプロファイリング
# install
cond install line_profiler
# 有効化
%load_ext line_profiler
# プロファイリング
%lprun -f func1 -f func2 method1(A) 

#依存関係を考慮したmodule再読み込み
import somelib
import importlib
importlib.reload(somelib)またはdreload(somelib)

クラスの内容表示javaのtostringと似た
def __rexp__(self):
    return XXXXXXX
	
ipython_config.py	
</pre>