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
```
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
deriveマクロは、structやenumへの就職を可能にするマクロ。
`#[derive()]`アトリビュートを型の前に記述することで実装を自動的に導出します。
実装されるものは、引数に指定した[こちらのトレイト](https://serde.rs/impl-deserialize.html)

`use serde::Deserialize;`で取り込んでいます。

htmlから渡されるPOSTリクエストのパラメータをパース（Deserialize）　するために記載されています。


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
#[derive(Error, Debug)]
enum MyError {
    #[error("Failed to render HTML")]
    AskamaError(#[from] askama::Error),

    #[error("Failed to get connection")]
    ConncectionPoolError(#[from] r2d2::Error),

    #[error("Failed SQL execution")]
    SQLiteError(#[from] rusqlite::Error),
}

#[derive(Template)]
#[template(path = "stopwatch.html")]
struct StopwatchTemplate {
    entries: Vec<TodoEntry>,
}
impl ResponseError for MyError {}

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
