.. _deal_unit_test_setting_mom:

取引単体テストの設定（MOMによるメッセージング）
==================================================

.. contents:: 目次
  :depth: 3
  :local:

機能概要
--------------------------------------------------
同期応答メッセージ送信を伴う取引単体テストは、キューを用意せずに実施する。本番用のメッセージングプロバイダと同じコンポーネント名で、テストデータに記述した内容から応答電文を生成して返すモックアップクラスを登録し、キューへ接続する処理を置き換える。テストの実装方法は\ :ref:`取引単体テスト（MOMによるメッセージング） <deal_unit_test_mom>`\ を参照。

使用方法
--------------------------------------------------

モックアップクラスを登録する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
同期応答メッセージ送信を伴う取引単体テストでは、テスティングフレームワークが提供するモックアップクラス\ :java:extdoc:`MockMessagingProvider <nablarch.test.core.messaging.MockMessagingProvider>`\ を使用する。このクラスを使用すると、キューへのアクセスは行われず、テストデータに記述した内容から応答電文が生成されて返される。コンポーネント設定ファイルに、次のとおり登録する。

.. code-block:: xml

  <!-- モックのメッセージングプロバイダ -->
  <component name="messagingProvider"
             class="nablarch.test.core.messaging.MockMessagingProvider"/>

コンポーネント名には、環境設定ファイルの\ ``messageSender.<リクエストID>.messagingProviderName``\ に指定した名前を使用する。リクエストIDごとの設定を持たない場合は、\ ``messageSender.DEFAULT.messagingProviderName``\ に指定した名前を使用する。本番用のコンポーネント設定ファイルと同じ名前で登録することで、モックアップクラスに置き換わる。

この設定が必要なのは取引単体テストだけであるため、テスト用のコンポーネント設定ファイルに記述する。設定ファイルを環境ごとに切り替える方法は\ :ref:`環境ごとにコンポーネントを切り替える方法(モックに切り替える方法) <how_to_change_componet_define>`\ を参照。

.. important::

  取引単体テストをアプリケーションサーバ上で実行する場合、モックアップクラスと、テストデータを解析するクラスは、アプリケーションの実行時に必要になる。そのため、次のモジュールを\ ``test``\ スコープで追加してはいけない。

  * ``nablarch-testing``\ （モックアップクラス）
  * ``nablarch-testing-yaml``\ （\ YAML\ 形式のテストデータを使う場合）
  * ``nablarch-testing-default-configuration``\ （コンポーネント設定ファイルでデフォルト設定を読み込む場合。\ :ref:`テストデータの読み込みの設定例 <deal_unit_test_setting_http_messaging-send_sync_test_data>`\ が参照する\ ``nullInterpreter``\ ・\ ``compositeInterpreter``\ などは、\ Excel\ 形式・\ YAML\ 形式のどちらでも、デフォルト設定で定義されている）

  \ :ref:`テスティングフレームワークの導入 <testing_framework_introduction>`\ などでは\ ``test``\ スコープで追加しているため、取引単体テスト用のビルド（\ Maven\ のプロファイルなどで本番用のビルドと分けたもの）では、\ ``test``\ スコープの宣言を、次のようにスコープを付けない宣言に置き換える。

  .. code-block:: xml

    <!-- テスティングフレームワーク（取引単体テスト用のビルド） -->
    <dependency>
      <groupId>com.nablarch.framework</groupId>
      <artifactId>nablarch-testing</artifactId>
    </dependency>
    <!-- YAML形式のテストデータを使う場合 -->
    <dependency>
      <groupId>com.nablarch.framework</groupId>
      <artifactId>nablarch-testing-yaml</artifactId>
    </dependency>
    <!-- コンポーネント設定ファイルでデフォルト設定を読み込む場合 -->
    <dependency>
      <groupId>com.nablarch.configuration</groupId>
      <artifactId>nablarch-testing-default-configuration</artifactId>
    </dependency>

  スコープを付けずに追加すると\ ``compile``\ スコープになり、これらのモジュールがwarファイルにも含まれる。取引単体テスト用のビルドで作ったwarファイルは、本番環境に配備しない。

応答電文のテストデータは、ベースディレクトリとテストデータを解析するコンポーネントをあわせて設定しないと読み込まれない。\ :ref:`同期応答メッセージ送信・HTTPメッセージ送信のテストデータの読み込みを設定する <deal_unit_test_setting_mom-send_sync_test_data>`\ を参照。

電文のフォーマットとデータの記述方法は\ :ref:`メッセージングのデータを記述する <testdata_notation-messaging_data>`\ を参照。

.. _deal_unit_test_setting_mom-send_sync_test_data:

同期応答メッセージ送信・HTTPメッセージ送信のテストデータの読み込みを設定する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
設定はHTTPメッセージングと共通である。\ :ref:`取引単体テストの設定（HTTPメッセージング） <deal_unit_test_setting_http_messaging>`\ の\ :ref:`同期応答メッセージ送信・HTTPメッセージ送信のテストデータの読み込みを設定する <deal_unit_test_setting_http_messaging-send_sync_test_data>`\ を参照。
