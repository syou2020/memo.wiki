[メリーおばさんのLinux講座](http://merry.whitesnow.jp/index.html)
[Shell 进阶指南](https://blog.csdn.net/wh211212/article/details/75186389)

[Unix shell](https://unix-shell.zeef.com/caleb.xu)
[Linux中 set、env、declare、exportなど,shell変数の区別](https://www.cnblogs.com/wfwenchao/p/6139039.html)

[Batsを使って手軽にCLIプログラムのテストをする](https://qiita.com/5t111111/items/c4a382c7dd896c353d03)

[超ウィザード級ハッカーのたのしみ bats](http://fj.hatenablog.jp/entry/2016/01/18/194730)

[Bashアプリケーションをテストする](https://postd.cc/bash%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E3%83%86%E3%82%B9%E3%83%88%E3%81%99%E3%82%8B/)

<pre>
#!/usr/bin/env bats

# ケース実行前の処理
# 処理が何もない場合エラーになるので、必要なときだけ実装する
setup() {
  mkdir test_dir
}

# ケース実行後の処理
# 処理が何もない場合エラーになるので、必要なときだけ実装する
teardown() {
  rmdir test_dir
}

@test "test sample" {
  # テスト対象処理はrunで実行する
  # runで実行することで、BATSの特殊変数等を利用できる
  run ./sample.sh

  # assertはテストコマンドで行う
  # status変数にはrunで実行したコマンドの終了ステータスが格納される
  [ "${status}" -eq 0 ]
  # output変数にはコマンドの出力内容が格納される
  [ "${output}" = "Success!" ]
  # lines変数には行毎に配列でコマンドの出力内容が格納される
  [ "${lines[0]}" = "Success!" ]
}
</pre>

[位置パラメーターの一括展開 $* $@ "$*" "$@" の違いを知れ](https://fumiyas.github.io/2016/12/15/positional-parameters.sh-advent-calendar.html)
$*, $@ の場合 (ダブルクォートに括られていない $*, $@):
位置パラメーターの各値がそれぞれ個別に展開された後、個別にワード分割やパス名展開などが適用されます。

"$*", "$@"の場合:
位置パラメーターの各値が展開されます。それだけです。 パラメーターの数は変化せず、ワード分割や各種展開もされません。

<pre>
#properties　キー＝valueを変数に変更
grep -v "[$]{" ${ENV_PROPERTIES} | sed -e 's/=/="/' | sed -e 's/$/"/' > /tmp/env.properties.$$
. /tmp/env.properties.$$
grep "[$]{" ${ENV_PROPERTIES} | sed -e 's/=/="/' | sed -e 's/$/"/' > /tmp/env.properties.$$
. /tmp/env.properties.$$

【 vmstat 】コマンド――仮想メモリやディスクI/Oの統計情報を表示する
vastat -a 1
top
</pre>