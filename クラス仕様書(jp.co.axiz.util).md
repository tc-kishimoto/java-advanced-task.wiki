# クラス仕様書
本課題で使用する想定のUtilityクラスを記載する。  
* 必ずしも本クラスのメソッドを使用する必要はないが、課題を進めるにあたって効果的なメソッドを定義しておく。  
* 記載のないメソッドを使用しても構わない。  

パッケージ名：jp.co.axiz.Util  
* PetUtilクラス  
本サイトで使用するUtilityメソッドをまとめたクラス。  
メソッド一覧  

|アクセス修飾子以外のキーワード|戻り値の型|メソッド名|引数|処理内容|
|----------------------------|----------|----------|----|-------|
|static|boolean|isNullorEmpty|String|引数で受け取った文字列がnullか空文字ならtrueを返す。|
|static|boolean|isNumber|String|引数で受け取った文字列が数値に変換できる場合はtrueを返す。|
|static|Integer|checkAndParseInt|String|引数で受け取った文字列が数値に変換できる場合は、数値に変換した値を返す。変換できない場合はnullを返す。<br>※index.jspのパスワードボックスの入力値を数値に変換する際に使用できる。|
|static|String|getOptionTitleStr|Pet|petInfo.jspの最後の項目のタイトル取得用メソッド。引数で受け取ったオブジェクトの型に応じて下記文字列を返却。<br>Dogの場合：散歩場所<br>Catの場合：お気に入り遊具<br>それ以外：追加情報なし<br>※petInfo.jspの最後の項目のタイトルの取得に使用できる。|
|static|String|getOptionStr|Pet|petInfo.jspの最後の項目の値取得用メソッド。引数で受け取ったオブジェクトの型に応じて下記文字列を返却。<br>Dogの場合：DogオブジェクトのgetWalkingPlace()メソッドの結果<br>Catの場合：CatオブジェクトのgetFavoriteItem()メソッドの結果<br>それ以外："-"<br>※petInfo.jspの最後の項目の値の取得に使用できる。|
|static|boolean|isDog|Pet|引数で受け取ったオブジェクトの型がDogならtrueを返却。|
|static|boolean|isCat|Pet|引数で受け取ったオブジェクトの型がCatならtrueを返却。|
|static|boolean|isAnimal|Pet|引数で受け取ったオブジェクトの型がAnimalならtrueを返却。(発展用)|
|static|boolean|isReptile|Pet|引数で受け取ったオブジェクトの型がReptileならtrueを返却。(発展用)|

