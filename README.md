# rust-polars-csv2parquet

#### Конвертация CSV-файлов в Parquet-файлы с ограничением максимального веса одно Parquet-файла до 45 МиБ.

## Установка и конвертация

#### Клонируйте репозиторий и перейдите в директорию проекта

```bash
git clone https://github.com/ak-dvlp/rust-polars-csv2parquet.git
cd rust-polars-csv2parquet
```

#### Добавьте CSV-файлы в папку data/csv

#### Выполните сборку и запуск проекта

```bash
cargo run --release
```

#### Заключение

Сконвертированные файлы попадут в папку `data/parquet`.
