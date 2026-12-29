# Rustrl

![lang](https://img.shields.io/badge/Lang-Rust-orange.svg)
![database](https://img.shields.io/badge/Database-sqlx+sqlite-green.svg)
![httpserver](https://img.shields.io/badge/Httpserver-axum-red.svg)

## What is this?
so basically is a mini URL shortener base full with rust, is accept long url and you give 8 character code and is direct with count clicks

##  Stack


| Htpp server | axum 0.8 |
| :---: | :---: |
| runtime | tokio 1|
| database | sqlx + sqlite |
| short code | nanoid 0.4|
| validationn url | url 2|
| expiry | rfc 3339 utc|
| json | serde|

## how to run
```
git clone https://github.com/reyzzzl/rustrl.git
cd rustrl
cargo run
```
> default in http://127.0.0.1:3000 btw


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/658f2625-71c5-41e6-95f7-11b417f27652" />


### env(optional)
```
DATABASE_URL=sqlite://rustrl.db \
BASE_URL=http://127.0.0.1:3000 \
BIND_ADDR=127.0.0.1:3000 \
cargo run
```

## endpoint already right now

| get | / | for health |
| :--: | :--: | :--: |
| post | /api/links | for link
| get | /api/link/{code} | detail and result click|
| delete | /api/links/{code} | delete link |
| get | /{code} | redirect |

## include code and expires

i add this feature. you can make cotume post in link, for example
```
curl -i -X POST localhost:3000/api/links \
-H 'content-type: application/json' \
-d '{
"url": "https://example/docs",
"code"= "docs"}'
```

if you not use code is automatically use nanoid for random path
> u can use expiry_at with standart rfc 3339

## file structure
```
rustrl/Cargo.toml #dependention
rustrl/main.rs #entry
rustrl/src/config.rs #read env
rustrl/src/db.rs # open sqlite
rustrl/src/error.rs #error
rustrl/models.rs #create model
rustrl/src/routes/links.rs #post api/links and get delete in /api/links/{code}
rustrl/src/services/links.rs #validation query and unit test
```
