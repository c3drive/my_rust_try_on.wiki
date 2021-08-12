Welcome to the my_rust_try_on wiki!

```rust
use actix_web::{get, http::header, post, web, App, HttpResponse, HttpServer, ResponseError};
```
これは、以下をネストしています。
```rust
use actix_web::get；
use actix_web::http::header；
use actix_web::post；
use actix_web::web；
use actix_web::App；
use actix_web::HttpResponse；
use actix_web::HttpServer；
use actix_web::ResponseError;
```
***

```rust
use actix_files as fs;
```
as で別名

***

```rust
use askama::Template;
use r2d2::Pool;
use r2d2_sqlite::SqliteConnectionManager;
use rusqlite::params;
use serde::Deserialize;
use thiserror::Error;
```
関数をスコープに持ち込むとき、慣例的なのは前者。
関数の親モジュールまでをuseで持ち込むことで、フルパスを繰り返して書くことを抑えつつ、関数がローカルで定義されていないことを明らかにできます。 
```rust
use crate::front_of_house::hosting;
hosting::add_to_waitlist()

use crate::front_of_house::hosting::add_to_waitlist;
add_to_waitlist();
```
一方で、構造体やenumその他の要素をuseで持ち込むときは、フルパスを書くのが慣例的です。 
```rust
use std::collections::HashMap;
let mut map = HashMap::new();
```
ただし例外があり、同じ名前の2つの要素をuseすることはできないので、親モジュールを使います。
```rust
use std::fmt;
use std::io;

fmt::Result
io::Result
```

別名での回避は可能。
```rust
use std::fmt::Result;
use std::io as IoResult;

Result
IoResult
```
***

```rust
#[derive(Deserialize)]
struct AddParams {
    text: String,
}
#[derive(Deserialize)]
struct DeleteParams {
    id: u32,
}
```
deriveマクロは、structやenumへの修飾を可能にするマクロです。
`#[derive(MACRO_NAME)]`アトリビュートを型の前に記述することで実装を自動的に導出します。
実装されるものは、引数に指定した`Deserialize`となり、`use serde::Deserialize;`で取り込んでいます。
htmlから渡されるPOSTリクエストのパラメータをパース（Deserialize）　するために記載されています。
実装を自動的に導出という表現は、日本語が難解ですが、この1行により[こちらのトレイト](https://serde.rs/impl-deserialize.html)がコンパイル時に追加実装されるイメージです。

***

```rust
struct TodoEntry {
    id: u32,
    text: String,
}

#[derive(Template)]
#[template(path = "index.html")]
struct IndexTemplate {
    entries: Vec<TodoEntry>,
}

#[derive(Template)]
#[template(path = "stopwatch.html")]
struct StopwatchTemplate {
    entries: Vec<TodoEntry>,
}
```
テンプレートの構造体は、`#[derive(Template)]`アトリビュートをつけて定義します。
`(path = "index.html")`で、テンプレートファイルへのパスを設定して対応づけています。
構造体の中のデータ`entries`は、テンプレート内がスコープとなりますのでテンプレート（index.html）側と一致している必要があります。

***

```rust
#[derive(Error, Debug)]
enum MyError {
    #[error("Failed to render HTML")]
    AskamaError(#[from] askama::Error),

    #[error("Failed to get connection")]
    ConncectionPoolError(#[from] r2d2::Error),

    #[error("Failed SQL execution")]
    SQLiteError(#[from] rusqlite::Error),
}
```
Enumは列挙型です。複数の型を列挙しMyErrorとして定義できます。

`#[error("{var}")]` ⟶ `write!("{}", self.var)`

`#[from]`でエラー種類ごとの定義をします。

https://docs.rs/thiserror/1.0.26/thiserror/

```rust
impl ResponseError for MyError {}

```
ResponseErrorをMyErrorに実装。/の戻り値にMyErrorを使います。

> ```rust
> #[get("/")]
> async fn index(db: web::Data<Pool<SqliteConnectionManager>>) -> Result<HttpResponse, MyError> {
> ```

Rustには例外がなく、失敗するかもしれない関数は戻り値としてstd::result::Resultを返すことで呼び出し元にエラーを伝えます。
なおResultの型は、以下。
```rust
pub enum Result<T, E> {
    Ok(T),
    Err(E),
}
```
`Result<T, E>`は、Result構造体がなんらかの型T、Eに関して、 ジェネリックで2つの列挙子（型Tの値を保持するOkと、 型Eの値を保持するErr）のあるenumです。
自分のコード内で、保持している値の型のみが異なる構造体やenum定義の場面を認識したら、 代わりにジェネリックな型を使用することで重複を避けることができます。

```rust
#[post("/add")]
async fn add_todo(
    params: web::Form<AddParams>,
    db: web::Data<r2d2::Pool<SqliteConnectionManager>>,
) -> Result<HttpResponse, MyError> {
    let conn = db.get()?;
    conn.execute("INSERT INTO todo (text) VALUES (?)", &[&params.text])?;
    Ok(HttpResponse::SeeOther()
        .header(header::LOCATION, "/")
        .finish())
}

#[post("/delete")]
async fn delete_todo(
    params: web::Form<DeleteParams>,
    db: web::Data<r2d2::Pool<SqliteConnectionManager>>,
) -> Result<HttpResponse, MyError> {
    let conn = db.get()?;
    conn.execute("DELETE FROM todo WHERE id=?", &[&params.id])?;
    Ok(HttpResponse::SeeOther()
        .header(header::LOCATION, "/")
        .finish())
}
```
`HttpResponse::SeeOther()`はステータスコード303をもつHttpResponseBuilder（構造体）を返す。

https://actix.rs/actix-web/actix_web/struct.HttpResponse.html#method.SeeOther

[[src](https://actix.rs/actix-web/src/actix_web/response/http_codes.rs.html#38)] / [[StatusCode](https://docs.rs/actix-http/0.1.5/actix_http/http/struct.StatusCode.html#associatedconstant.SEE_OTHER)]

`HttpResponseBuilder.header()`はレスポンスヘッダをセット。非推奨。。LOCATIONヘッダの値を`/`にすることでリダイレクトを達成。

https://actix.rs/actix-web/actix_web/struct.HttpResponseBuilder.html#method.header

`HttpResponseBuilder.finish()`は、空のボディを設定し、HttpResponseを返す。

https://actix.rs/actix-web/actix_web/struct.HttpResponseBuilder.html#method.finish
***

```rust
#[get("/")]
async fn index(db: web::Data<Pool<SqliteConnectionManager>>) -> Result<HttpResponse, MyError> {
    let conn = db.get()?;
    let mut statement = conn.prepare("SELECT id, text FROM todo")?;
    let rows = statement.query_map(params![], |row| {
        let id = row.get(0)?;
        let text = row.get(1)?;
        Ok(TodoEntry { id, text })
    })?;

    let mut entries = Vec::new();
    for row in rows {
        entries.push(row?);
    }
    let html = IndexTemplate { entries };
    let response_body = html.render()?;
    Ok(HttpResponse::Ok()
        .content_type("text/html")
        .body(response_body))
}

#[get("/stopwatch")]
async fn stopwatch(db: web::Data<Pool<SqliteConnectionManager>>) -> Result<HttpResponse, MyError> {
    let conn = db.get()?;
    let mut statement = conn.prepare("SELECT id, text FROM todo")?;
    let rows = statement.query_map(params![], |row| {
        let id = row.get(0)?;
        let text = row.get(1)?;
        Ok(TodoEntry { id, text })
    })?;

    let mut entries = Vec::new();
    for row in rows {
        entries.push(row?);
    }
    let html = StopwatchTemplate { entries };
    let response_body = html.render()?;
    Ok(HttpResponse::Ok()
        .content_type("text/html")
        .body(response_body))
}
```
`async` - 現在のスレッドをブロックする代わりにFutureを返す
`await` - Futureの結果が準備できるまで実行を停止する

`HttpResponse::Ok()`はステータスコード200をもつHttpResponseBuilder（構造体）を返す。

https://actix.rs/actix-web/actix_web/struct.HttpResponse.html#method.Ok

[[src](https://actix.rs/actix-web/src/actix_web/response/http_codes.rs.html#21)] / [[StatusCode](https://docs.rs/actix-http/0.1.5/actix_http/http/struct.StatusCode.html#associatedconstant.OK)]

`HttpResponseBuilder.content_type()`はレスポンスコンテントタイプをセット。

https://actix.rs/actix-web/actix_web/struct.HttpResponseBuilder.html#method.content_type

`HttpResponseBuilder.body()`は、HttpResponseを返す。

https://actix.rs/actix-web/actix_web/struct.HttpResponseBuilder.html#method.body

関数の戻り値は、矢印(->)の後に型を書いて宣言します。
Rustでは、関数の戻り値は、関数本体ブロックの最後の式の値と同義です。 
returnキーワードで関数から早期リターンし、値を指定することもできますが、多くの関数は最後の式を暗黙的に返します。 
今回の場合、`-> Result<HttpResponse, MyError>`つまり`Result`が戻り値です。
以下が最後の式となり、戻り値となりますので、これをOk()で包み、Resultにします。
```rust
    Ok(HttpResponse::Ok()
        .content_type("text/html")
        .body(response_body))
```
Err()は明示していません。
どこかの行でErr()が発生した場合、そのErr()がreturnされます。

***

```rust
#[actix_web::main]
async fn main() -> Result<(), actix_web::Error> {
    let manager = SqliteConnectionManager::file("todo.db");
    let pool = Pool::new(manager).expect("Failed to initialize the connection pool.");
    let conn = pool
        .get()
        .expect("Failed to get the connection from the pool.");
    conn.execute(
        "CREATE TABLE IF NOT EXISTS todo (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            text TEXT NOT NULL
        )",
        params![],
    )
    .expect("Failed to create a table `todo`.");
    HttpServer::new(move || {
        App::new()
            .service(index)
            .service(stopwatch)
            .service(add_todo)
            .service(delete_todo)
            .service(fs::Files::new("/static", "./static").show_files_listing())
            .data(pool.clone())
    })
    .bind("0.0.0.0:8080")?
    .run()
    .await?;
    Ok(())
}
```
***
