.. _testdata_converter:

テストデータ変換ツール
==================================================

.. contents:: 目次
  :depth: 3
  :local:

機能概要
--------------------------------------------------
テストデータ変換ツールは、テスティングフレームワークのテストデータを\ Excel\ 形式と\ YAML\ 形式の間で相互に変換する。\ Excel\ 形式で記述してきた既存のテストデータを、AIエージェントが扱いやすい\ YAML\ 形式へ移せる。

変換した\ YAML\ 形式のテストデータをテスティングフレームワークに読ませるには、\ :ref:`テストデータの設定（形式・配置・記述の省略） <testdata_setting>`\ の\ :ref:`テストデータの形式をYAMLに変更する <testdata_setting-yaml>`\ を行う。

本ツールは、\ Excel\ 形式と\ YAML\ 形式のどちらか一方を正とするのではなく、両者の間に、テスティングフレームワークの仕様上の意味だけを持つ中間モデルを置く。\ Excel\ 形式と\ YAML\ 形式は、その意味をそれぞれの記法で表したものとして扱う。変換は、変換元の形式を中間モデルへ読み込み、その中間モデルを変換先の形式へ書き出すことで行う。

変換元と変換先には、\ Excel\ 形式・\ YAML\ 形式のどちらでも指定できる。変換元と変換先に同じ形式を指定した場合は、中間モデルへ読み込んで同じ形式へ書き戻す動作になり、既存のテストデータが中間モデルで正しく表現できるかの確認に使える。この場合は、出力ディレクトリに入力ディレクトリと別のディレクトリを指定する。変換ではコメントなどテスティングフレームワークが読まない情報を除去するため（\ :ref:`意味を変えずに往復できる <testdata_converter-round_trip>`\ 参照）、入力のファイルをその場で上書きすると元に戻せない。出力するファイルが入力のファイル自身になる場合は、上書きの指定によらず変換を中断する。

.. image:: images/testdata_converter/converter_components.png
  :scale: 100

.. tip::

  YAML\ 形式へ書き出す値は、値なしを除いてすべてダブルクォートで囲む。\ YAML\ の仕様では、囲まない\ ``123``\ は数値と解釈され、また前後の空白が脱落する。数値や空白を文字列として保つには、囲む必要がある。値なしだけは、文字列の\ ``"null"``\ と区別するためクォートなしの\ ``null``\ で表す。読み込み時は\ YAML\ のライブラリが囲みのダブルクォートを取り除くため、囲みが値に残ることはない。

  カラム名・ディレクティブ名など、テストデータの作成者が決める名前のキーも、同じ理由でダブルクォートで囲む。囲まない\ ``null``\ ・\ ``true``\ ・\ ``1``\ などのキーは、文字列ではなく値なし・真偽値・数値と解釈されるためである。\ ``table``\ ・\ ``rows``\ など、記法が定めるキーは囲まない。

.. _testdata_converter-round_trip:

意味を変えずに往復できる
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
ある形式から中間モデルを経て同じ形式へ往復したとき、テスティングフレームワークの仕様上の意味は変わらない。中間モデルは両形式に共通であるため、\ Excel\ 形式から\ YAML\ 形式へ変換して再び\ Excel\ 形式へ戻した場合も、仕様上の意味は変わらない。中間モデルが保持する情報と、保持しない情報は次のとおりである。

.. list-table::
  :class: white-space-normal
  :widths: 25,75
  :header-rows: 1

  * - 区分
    - 中間モデルでの扱い
  * - 構造
    - 解析済みの状態で保持する。レコードレイアウトの区切り、各行の役割、フィールド名と値の対応を持つ
  * - 値
    - 未変換のまま保持する。\ ``${systemTime}``\ などの特殊記法は解決せず、文字列として持つ
  * - 意図のある情報
    - 無損失で保持する。空欄のレコード種別が該当する
  * - 意味を持たない情報
    - 保持しない。コメント、マーカーカラム、データブロックの外側にある空行は除去する

YAML形式のテストデータの記述ミスを検出できる
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
本ツールは、\ YAML\ 形式のテストデータを検証するクラス\ ``YamlTestDataValidator``\ を提供している。手で書いた\ YAML\ 形式のテストデータの記述ミスを、テストを実行する前に見つけるために使う。検査する内容は次の8つである。

* YAML\ として解析できること
* ``nablarch-testing-yaml``\ が提供するJSON Schema（\ :ref:`テストデータの書き方 <testdata_notation>`\ 参照）に適合すること
* レコード定義のフィールド数と、各データ行の要素数が一致すること
* 同一のレコード定義内でフィールド名が重複しないこと
* ディレクティブ名が既知のものであること
* ディレクティブ名がフレームワーク制御ヘッダに混入していないこと
* テーブルのカラム名が、大文字・小文字の違いだけで重複していないこと（テスティングフレームワークはテーブルのカラム名を大文字にするため、重複すると後に書いた値だけが使われる）
* ファイルを読み込めること

.. tip::

  検証は変換の処理経路には組み込まれておらず、変換の実行時に自動では呼び出されない。検査したい場合は明示的に呼び出す。

往復で再現されないもの
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
本ツールは、どの形式の間で変換しても、テスティングフレームワークの仕様上の意味を保つ（\ :ref:`意味を変えずに往復できる <testdata_converter-round_trip>`\ 参照）。形式ごとの表現は変わっても、テストの内容は変わらない。そのうえで、往復で再現されないものと、本ツールの決めをここに挙げる。再現されないのは、テスティングフレームワークが読まない情報だけである。

**再現されないもの**\ 。いずれもテスティングフレームワークが読まない。

* \ Excel\ 形式のセルの色・書式・結合セルと、\ YAML\ 形式のコメント。\ Excel\ 形式へ書き出す際の整形は、\ :ref:`Excel形式の出力を整形する <testdata_converter-xls_format>`\ の設定に従って新たに付与される。設定しない場合はデフォルト値が適用される
* マーカーカラムの値。消えるのは値だけで、エントリ自体は残る（\ :ref:`コメント・マーカーカラム・空エントリを扱う <testdata_notation-comment_and_marker>`\ 参照）。例外として、カラム名の行をマーカーカラムだけで構成したデータブロックは、エントリの数と並びが意味を持つため、マーカーカラムとその値を保ったまま変換する（\ :ref:`記載例 <testdata_examples-comment_and_marker>`\ ）
* テーブルと\ ``LIST_MAP``\ のカラム名の行にある、行末の空セル。テスティングフレームワーク自身が\ Excel\ 形式から読み込む時点で取り除いている
* シートとデータブロックの並び。シートは、シート名（\ YAML\ 形式ではファイル名）の順に並べ直す。\ Excel\ 形式へ書き出すときは、テーブル・ファイル・グループIDを持つ同期応答メッセージ送信の電文を、データタイプとグループIDの組ごとにまとめて書く。\ Excel\ 形式では、同じグループのデータブロックの間に別のデータブロックを挟むと、後ろのデータブロックがグループとして読まれないためである。テスティングフレームワークはシート名と識別子でデータを取得するため、並びが変わっても、読まれるデータは変わらない。ただし、\ YAML\ 形式の同期応答メッセージ送信の電文を識別子の値だけで読む場合は、変換の前後で読まれるエントリが変わることがある（\ :ref:`グループIDによる使い分け <testdata_notation-group_id>`\ の\ YAML\ 形式の場合を参照）

**そのまま保たれるもの**\ （消えると誤解しやすいもの）

* テスティングフレームワーク独自の特殊記法（\ ``${systemTime}``\ ・\ ``${binaryFile:...}``\ など）。本ツールは解釈せず、記法のまま変換先の形式へ書き出す。これらの記法は、テストの実行時にテスティングフレームワークが解釈する（\ :ref:`記載例 <testdata_examples-special_notation>`\ ）
* データ行の空セル。記法が意味を定めており（すべての要素が空のエントリの読み飛ばしなど。\ :ref:`テストデータの書き方 <testdata_notation>`\ 参照）、本ツールはその意味を保って変換する（\ :ref:`記載例 <testdata_examples-comment_and_marker>`\ ）

**本ツールの決め**

* カラム名を1つも持たないテーブルデータを\ Excel\ 形式へ書き出すときは、カラム名の行に置くマーカーカラムの名前を\ ``[EMPTY]``\ とする。マーカーカラムを置くこと自体はテストデータの記法が定めるところで（\ :ref:`テーブルのデータを記述する <testdata_notation-table_data>`\ 参照）、名前が本ツールの決めである（\ :ref:`記載例 <testdata_examples-empty_table>`\ ）
* 収集方式が「グループ」のデータタイプ（テーブル・ファイル・同期応答メッセージ送信の電文）で、同じデータタイプと同じグループIDのデータブロックの間に別のデータブロックを挟んだシートは、\ Excel\ 形式ではテスティングフレームワークが収集を途中で終え、後ろのデータブロックをグループとして読まない（\ :ref:`グループIDによる使い分け <testdata_notation-group_id>`\ 参照）。\ YAML\ 形式にはこの中断に相当する記法が無いため、本ツールは読まれなかったデータブロックを出力せずに変換を続け、警告を出す。出力しないのは、テスティングフレームワークが読んでいなかったデータブロックだけである（グループIDの\ :ref:`記載例 <testdata_examples-group_id>`\ ）

  ただし、同期応答メッセージ送信の電文は、取引単体テストのモックアップクラスが読む場合のように、グループIDを問わず識別子の値だけで読まれることもある。この読み方では、シートの中で同じデータタイプ・識別子の最初のデータブロックであれば、間に別のデータブロックを挟んだ後ろのデータブロックも読まれる。そのため、本ツールは、読まれなかったデータブロックのうちこれに当たるものを、グループIDを除いて（グループIDを持たない電文ではそのまま）元の位置に出力する。警告は、出力しないデータブロックと、元の位置に出力するデータブロックを分けて出す
* \ Excel\ 形式の\ ``LIST_MAP``\ の識別子の行にグループIDが書かれている場合は、グループIDを除いて変換し、警告を出す。テスティングフレームワークは\ ``LIST_MAP``\ を識別子だけで取得し、グループIDを使わないためである。\ YAML\ 形式の\ ``list_maps``\ にはグループIDを書く項目が無い
* \ Excel\ 形式の1つのシートに、同じ識別子の\ ``LIST_MAP``\ または\ ``MESSAGE``\ が複数ある場合は、テスティングフレームワークと同じく最初のデータブロックだけを変換し、2つ目以降は出力しない。\ ``LIST_MAP``\ では出力しないことを警告し、\ ``MESSAGE``\ では警告を出さない
* \ Excel\ 形式のテーブルと\ ``LIST_MAP``\ で、カラム名の行に同じ名前のカラムが複数ある場合は、右側の列の値を採用し、警告を出して変換を続ける。テスティングフレームワークも\ Excel\ 形式から読み込む際に右側の列の値を採用するため、同じ結果になる。警告には、ファイル名・シート名・データブロックの識別子・重複したカラム名が含まれる。意図しない重複であれば、変換元のカラム名の行を確認する
* ファイル・電文のディレクティブは、データブロックに書かれたものと\ ``file-type``\ だけを出力する。\ :ref:`ディレクティブのデフォルト値 <testdata_setting-directive_defaults>`\ や、テスティングフレームワークが補う既定値（可変長ファイルの\ ``field-separator``\ の\ ``,``\ など）は出力しない。出力すると、変換した時点のデフォルト値や既定値がデータブロックに書き込まれ、変換した後にデフォルト値の設定を変えても、そのデータブロックには反映されなくなるためである

.. _testdata_converter-unconvertible:

変換できないテストデータ
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
次のテストデータは、テスティングフレームワークと同じ意味に変換できないか、変換先の形式で表せないため、本ツールは変換を中断する。例外のメッセージに、原因のデータブロックや名前が含まれる。中断した場合も、それまでに書き出したファイルは残る。

* \ Excel\ 形式のデータブロックで、グループIDに\ ``=``\ を含む（例: ``SETUP_TABLE[a=b]=FOO``\ ）。データタイプによらず中断する。グループIDには\ ``=``\ を使えない（\ :ref:`グループIDによる使い分け <testdata_notation-group_id>`\ 参照）。\ YAML\ 形式の\ ``group_id``\ に\ ``=``\ を含む場合は、読み込むときのスキーマ検証で中断する
* 入力ディレクトリ配下の同じディレクトリに、拡張子だけが違う\ ``.xls``\ と\ ``.xlsx``\ のファイル（例: ``A.xls``\ と\ ``A.xlsx``\ ）がある。テスティングフレームワークは\ ``.xls``\ のファイルを先に読み、\ ``.xlsx``\ のファイルを読まないためである。\ ``<includes>``\ ・\ ``<excludes>``\ で一方を対象から外しても中断する
* \ YAML\ 形式の固定長ファイル・電文で、フィールドの長さ（\ ``length``\ ）を省略している。または、可変長ファイルのフィールドに長さを書いている。記法上、固定長ではフィールドごとに長さが必要で、可変長では\ Excel\ 形式に長さを書く行が無いためである
* \ Excel\ 形式へ書き出すときに、シート名になる\ YAML\ ファイルの名前（拡張子を除く）が31文字を超える。\ Excel\ のシート名の上限が31文字であるためである。大文字・小文字だけが違う名前の\ YAML\ ファイルが同じディレクトリにある場合も、\ Excel\ では同じシート名になるため中断する
* \ Excel\ 形式へ書き出すときに、ファイル・電文で、2つ目以降のレコードにレコード種別（\ ``record_type``\ ）が無い。\ Excel\ 形式では、レコード種別の無い行は、直前のレコードのデータ行として読まれるためである。\ ``default``\ ・\ ``Default``\ と書いたレコード種別も、無いものとして扱う
* \ Excel\ 形式へ書き出すときに、カラム名・フィールド名などの名前が\ ``//``\ で始まる。\ Excel\ 形式では、\ ``//``\ で始まるセルはコメントとして読み飛ばされるためである

また、\ Excel\ 形式のファイル・電文のフィールド名称行で、フィールド名やレコード種別をダブルクォートで囲んだテストデータは、正しく変換できない。テスティングフレームワークは囲みを外して読むが、本ツールは外さないためである。フィールド名を囲んだ場合は、変換を中断する。この場合の例外のメッセージには、ブック・シート・データブロックが含まれない。レコード種別だけを囲んだ場合は、中断せずに、囲みが値に残ったまま変換される。フィールド名称行のフィールド名とレコード種別は、ダブルクォートで囲まずに書く。

.. _testdata_converter-setup:

導入
--------------------------------------------------
本ツールは、Mavenプラグインとして実行する方法と、\ Java\ のコードから呼び出す方法の2通りで使用できる。既存のテストデータをまとめて変換する場合はMavenプラグインを、テストの実行時に変換する場合は\ Java\ のコードを使う。どちらを使うかによって、pom.xmlへの追加内容が異なる。

Mavenプラグインとして実行する場合は、pom.xmlにプラグインを追加する。

.. code-block:: xml

  <build>
    <plugins>
      <!-- テストデータ変換ツール -->
      <plugin>
        <groupId>com.nablarch.framework</groupId>
        <artifactId>nablarch-testing-converter</artifactId>
        <version>TBD_NTF_CONVERTER_VERSION</version>
      </plugin>
    </plugins>
  </build>

プラグインの\ ``<version>``\ は必ず記述する。\ Nablarch\ の\ BOM\ （\ ``nablarch-bom``\ ）が管理するのは依存関係のバージョンだけで、プラグインのバージョンは管理しない。\ ``<version>``\ を省略すると、\ Maven\ が警告を出し、使われるバージョンが定まらない。

Java\ のコードから呼び出す場合は、pom.xmlに\ ``nablarch-testing-converter``\ を依存関係として追加する。

.. code-block:: xml

  <!-- テストデータ変換ツール -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-converter</artifactId>
    <scope>test</scope>
  </dependency>

使用方法
--------------------------------------------------
あらかじめ\ :ref:`導入 <testdata_converter-setup>`\ の手順を済ませておく。

Mavenプラグインで一括変換する場合も、\ Java\ のコードから変換を呼び出す場合も、入力ディレクトリ配下を再帰的に探索し、入力ディレクトリからの相対パスを保ったまま出力ディレクトリへ書き出す。変換元が\ Excel\ 形式の場合は、拡張子が\ ``.xls``\ のファイルと\ ``.xlsx``\ のファイルをどちらも対象とする。\ Excel\ 形式と\ YAML\ 形式ではデータセクションのまとめ方が異なるため、出力の構造は次のように読み替わる。

.. list-table::
  :class: white-space-normal
  :widths: 22,39,39
  :header-rows: 1

  * - 変換の方向
    - 入力
    - 出力
  * - Excel\ 形式から\ YAML\ 形式へ
    - ブック\ ``foo/bar.xlsx``
    - ディレクトリ\ ``foo/bar/``\ と、その配下の\ ``<シート名>.yaml``
  * - YAML\ 形式から\ Excel\ 形式へ
    - ディレクトリ\ ``foo/bar/``
    - ブック\ ``foo/bar.xlsx``\ と、その中のデータセクションごとのシート

Excel\ 形式へは、変換元の拡張子によらず常に\ ``.xlsx``\ で書き出す。出力先に同名の\ ``.xls``\ のファイル（上の例では\ ``foo/bar.xls``\ ）がある場合は、上書きの指定によらず変換を中断する。テスティングフレームワークは同名の\ ``.xls``\ のファイルを\ ``.xlsx``\ のファイルより先に読むため、書き出した\ ``.xlsx``\ のファイルが読まれなくなるからである。\ ``.xls``\ のファイルを削除するか、別の出力ディレクトリを指定する。

.. important::

  YAML\ 形式へ書き出す場合、本ツールはデータセクションごとに\ YAML\ ファイルを書き出すだけで、出力ディレクトリにある他のファイルは削除しない。変換元の\ Excel\ 形式のテストデータからシートを削除したり、シート名を変更したりしたあとで変換し直すと、元のシートの\ YAML\ ファイルが残る。残ったファイルを\ Excel\ 形式へ変換すると、削除したシートが復元される。このようなファイルが残っている場合は、本ツールがファイル名を警告のログに出力する。シートを削除したり、シート名を変更したりしたあとは、出力ディレクトリの該当するディレクトリを削除してから変換する。

Mavenプラグインで一括変換する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
``convert``\ ゴールを実行する。次の例は、\ Excel\ 形式のテストデータと同じディレクトリに\ YAML\ 形式のテストデータを書き出す。

.. code-block:: bash

  mvn com.nablarch.framework:nablarch-testing-converter:convert \
    -Dnablarch-testing-converter.from=xls \
    -Dnablarch-testing-converter.to=yaml \
    -Dnablarch-testing-converter.input=src/test/java/com/example/batch \
    -Dnablarch-testing-converter.output=src/test/java/com/example/batch

pom.xmlのないディレクトリでも実行できる。

指定できるパラメータは次のとおりである。いずれも、コマンドラインの\ ``-D``\ オプションでも、pom.xmlの\ ``<configuration>``\ でも指定できる。pom.xmlに書く場合の要素名は、パラメータ名から\ ``nablarch-testing-converter.``\ を除いたものである。

.. list-table::
  :class: white-space-normal
  :widths: 42,10,12,36
  :header-rows: 1

  * - パラメータ
    - 必須
    - デフォルト
    - 説明
  * - ``nablarch-testing-converter.from``
    - ○
    -
    - 変換元の形式。\ ``xls``\ または\ ``yaml``\ を指定する
  * - ``nablarch-testing-converter.to``
    - ○
    -
    - 変換先の形式。\ ``xls``\ または\ ``yaml``\ を指定する
  * - ``nablarch-testing-converter.input``
    - ○
    -
    - 入力ディレクトリ
  * - ``nablarch-testing-converter.output``
    - ○
    -
    - 出力ディレクトリ
  * - ``nablarch-testing-converter.overwrite``
    -
    - ``false``
    - 出力先に同名のファイルがある場合に上書きするかどうか。\ ``false``\ の場合、同名のファイルがあると変換を中断する。\ ``true``\ の場合も、出力するファイルが入力のファイル自身になるときは変換を中断する

変換の対象を絞り込む設定は、pom.xmlの\ ``<configuration>``\ に記述する。いずれも複数指定でき、子要素に1件ずつ記述する。

.. list-table::
  :class: white-space-normal
  :widths: 24,76
  :header-rows: 1

  * - 設定項目
    - 説明
  * - ``<includes>``
    - 変換対象とするglobパターン。子要素\ ``<include>``\ に記述する。入力ディレクトリからの相対パスに対して評価する。評価の対象は、変換元が\ Excel\ 形式のときはブックファイル、\ YAML\ 形式のときは\ YAML\ ファイルを含むディレクトリである。省略時は全件を対象とする
  * - ``<excludes>``
    - 変換対象から除外するglobパターン。子要素\ ``<exclude>``\ に記述する。評価の対象は\ ``<includes>``\ と同じである。省略時は除外しない
  * - ``<excludeSheets>``
    - 変換対象から除外するシート名。子要素\ ``<excludeSheet>``\ に記述する。テストデータの記法に従っていないシート（メモや作業用のシートなど）を除外するために使う。変換元が\ YAML\ 形式のときはシートの概念がないため無視される。省略時は除外しない

.. code-block:: xml

  <plugin>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-converter</artifactId>
    <version>TBD_NTF_CONVERTER_VERSION</version>
    <!-- <build><plugins> の内側に記述する -->
    <configuration>
      <excludeSheets>
        <excludeSheet>abnormalCase</excludeSheet>
      </excludeSheets>
    </configuration>
  </plugin>

Javaのコードから変換を呼び出す
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
変換を呼び出すクラスは\ ``nablarch.test.tool.converter.TestDataConverter``\ である。テストデータの形式変換を拡張する\ :java:extdoc:`nablarch.test.core.file.TestDataConverter <nablarch.test.core.file.TestDataConverter>`\ とは別のクラスである。変換元・変換先の形式と入出力ディレクトリだけを指定する場合は、4引数の\ ``convert``\ メソッドを呼び出す。戻り値は、変換したコンテナの件数である。コンテナは、\ Excel\ 形式ではブック、\ YAML\ 形式ではディレクトリであり、テストクラス1つ分のテストデータに相当する。

.. code-block:: java

  int count = TestDataConverter.convert(
          DataFormat.XLS, DataFormat.YAML,
          Paths.get("src/test/java/com/example/batch"),
          Paths.get("src/test/java/com/example/batch"));

絞り込みや上書きの可否を指定する場合は、\ ``ConversionRequest``\ を組み立てて渡す。絞り込みの条件は、Mavenプラグインの\ ``<includes>``\ ・\ ``<excludes>``\ ・\ ``<excludeSheets>``\ に対応する\ ``include``\ ・\ ``exclude``\ ・\ ``excludeSheet``\ メソッドで1件ずつ追加する。まとめて渡す場合は\ ``includes``\ ・\ ``excludes``\ ・\ ``excludeSheets``\ メソッドにリストを渡す。

.. code-block:: java

  ConversionRequest request = new ConversionRequest.Builder()
          .sourceFormat(DataFormat.XLS)
          .targetFormat(DataFormat.YAML)
          .inputPath(Paths.get("src/test/java/com/example/batch"))
          .outputPath(Paths.get("src/test/java/com/example/batch"))
          .overwrite(true)
          .include("**/*Test.xlsx")
          .excludeSheet("abnormalCase")
          .build();

  int count = TestDataConverter.convert(request);

.. tip::

  出力先に一時ディレクトリを渡せば、変換結果をバージョン管理下に置かずに済む。テストの実行のたびに\ Excel\ 形式のテストデータを\ YAML\ 形式へ変換して読ませる、といった使い方ができる。\ ``TestDataConverter``\ は出力先を引数で受け取るだけで一時か永続かを区別しないため、後始末はテストコード側で行う。

YAML形式のテストデータを検査する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
``YamlTestDataValidator``\ のインスタンスを生成し、検査対象のディレクトリを指定して\ ``validate``\ メソッドを呼び出す。戻り値は、検出した問題を表す\ ``ValidationError``\ のリストである。問題がなければ空のリストを返す。

.. code-block:: java

  List<ValidationError> errors = new YamlTestDataValidator()
          .validate(Paths.get("src/test/java/com/example/batch/ProjectActionTest"));

.. important::

  指定したディレクトリの直下にある\ ``.yaml``\ ファイルだけを検査し、サブディレクトリはたどらない。テストクラス1つ分のテストデータが置かれたディレクトリを指定する。上位のディレクトリを指定すると、1件も検査しないまま空のリストが返る。

.. _testdata_converter-xls_format:

Excel形式の出力を整形する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
YAML\ 形式へ書き出す場合、本ツールは記法どおりに書くだけで、整形の設定を持たない。AIエージェントが読むことを前提としているためである。\ Excel\ 形式へ書き出す場合は、人が見て編集することを前提に、行の種別ごとの装飾やレイアウトを付けて読みやすく整える。この整形は設定で変更でき、設定しなかった項目にはデフォルト値が適用される。

設定できる項目とデフォルト値は次のとおりである。背景色は、Mavenプラグインでは\ Apache POI\ の\ ``IndexedColors``\ の列挙定数名（\ `IndexedColorsの一覧(外部サイト、英語) <https://poi.apache.org/apidocs/dev/org/apache/poi/ss/usermodel/IndexedColors.html>`_\ 参照）で、\ Java\ のコードでは\ ``IndexedColors.AQUA.getIndex()``\ が返すインデックス値で指定する。

.. list-table::
  :class: white-space-normal
  :widths: 26,18,20,36
  :header-rows: 1

  * - 設定項目
    - デフォルト
    - Java\ のメソッド
    - 説明
  * - ``testShotsHeaderColor``
    - ``LIME``
    - ``withTestShotsHeaderColor``
    - テストショット一覧（\ ``LIST_MAP``\ のうち識別子が\ ``testShots``\ のデータブロック）のヘッダ行の背景色
  * - ``setupHeaderColor``
    - ``PALE_BLUE``
    - ``withSetupHeaderColor``
    - ``SETUP_TABLE``\ ・\ ``SETUP_FIXED``\ ・\ ``SETUP_VARIABLE``\ のヘッダ行の背景色
  * - ``expectedHeaderColor``
    - ``LIGHT_YELLOW``
    - ``withExpectedHeaderColor``
    - ``EXPECTED_``\ で始まるデータブロックと\ ``RESPONSE_``\ で始まるデータブロックのヘッダ行の背景色
  * - ``otherHeaderColor``
    - ``LAVENDER``
    - ``withOtherHeaderColor``
    - ``MESSAGE``\ ・\ ``LIST_MAP``\ （識別子が\ ``testShots``\ 以外）のヘッダ行の背景色
  * - ``markerColumnColor``
    - ``LIGHT_ORANGE``
    - ``withMarkerColumnColor``
    - カラム名が0件のデータブロックに合成されるマーカーカラム（\ ``[EMPTY]``\ ）の背景色。入力に元からあったマーカーカラムは中間モデルに入らないため、着色の対象にならない
  * - ``autoColumnWidth``
    - ``true``
    - ``withAutoColumnWidth``
    - 各列の値の最大文字数に合わせて列幅を自動調整するかどうか
  * - ``maxColumnWidthChars``
    - ``20``
    - ``withMaxColumnWidthChars``
    - 列幅を自動調整する場合の上限文字数。1以上を指定する
  * - ``drawBlockBorder``
    - ``true``
    - ``withBlockBorder``
    - データブロックの外枠に細線の罫線を引くかどうか
  * - ``drawCellBorder``
    - ``true``
    - ``withCellBorder``
    - データブロック内のセル間に罫線を引くかどうか
  * - ``displayGridlines``
    - ``false``
    - ``withDisplayGridlines``
    - シートのグリッド線を表示するかどうか
  * - ``blankRowsBetweenBlocks``
    - ``1``
    - ``withBlankRowsBetweenBlocks``
    - データブロックの間に挿入する空行数。0以上を指定する

Mavenプラグインでは、pom.xmlの\ ``<configuration>``\ に\ ``<xlsOutput>``\ を追加し、設定項目名を要素名として記述する。

.. code-block:: xml

  <plugin>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-converter</artifactId>
    <version>TBD_NTF_CONVERTER_VERSION</version>
    <!-- <build><plugins> の内側に記述する -->
    <configuration>
      <xlsOutput>
        <setupHeaderColor>AQUA</setupHeaderColor>
        <drawCellBorder>false</drawCellBorder>
        <blankRowsBetweenBlocks>2</blankRowsBetweenBlocks>
      </xlsOutput>
    </configuration>
  </plugin>

Java\ のコードでは、\ ``ExcelFormatConfig.defaults()``\ を基点に、上表の「\ Java\ のメソッド」列のメソッドで値を差し替え、\ ``ConversionRequest``\ に渡す。

.. code-block:: java

  ExcelFormatConfig config = ExcelFormatConfig.defaults()
          .withSetupHeaderColor(IndexedColors.AQUA.getIndex())
          .withCellBorder(false)
          .withBlankRowsBetweenBlocks(2);

  ConversionRequest request = new ConversionRequest.Builder()
          .sourceFormat(DataFormat.YAML)
          .targetFormat(DataFormat.XLS)
          .inputPath(Paths.get("src/test/java/com/example/batch"))
          .outputPath(Paths.get("src/test/java/com/example/batch"))
          .overwrite(true)
          .excelFormatConfig(config)
          .build();
