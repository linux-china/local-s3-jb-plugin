<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# local-s3-jb-plugin Changelog

## [Unreleased]


## 0.1.5 - 2026-12-25

### Fixed

- Fix some bugs from local-s3

## 0.1.4 - 2026-12-18

### Fixed

- Fix some bugs from local-s3

## 0.1.3 - 2026-12-09

### Added

- Add object annotation actions support
- Add GetPart action support
- Fix some bugs

## 0.1.2 - 2026-11-30

### Fixed

- Fix some bugs in local-s3 implementation
- Fix class loader confliction problem for netty

## 0.1.1 - 2026-10-26

### Fixed

- Fix some compatible bugs with Iceberg REST Catalog
- Fix some S3 Vectors/Tables bugs

## 0.1.0 - 2026-10-21

### Added

- Init version: plugin settings, Big Data tools compatible
- Light and fast: only Netty Jackson 3, and H2 MVStore dependencies
- S3 compatible API: http://127.0.0.1:39090
- Credential support
- TLS support
- Iceberg REST Catalog
- Admin UI: http://127.0.0.1:39090/_admin/ui
- Web Hosting: http://127.0.0.1:39090
- Project buckets and seed data: `.locals3.json` at the project root
- Copy Connection As...: `.env`, DuckDB S3 secret, Spring Boot `application.properties` (Spring Cloud AWS) and AWS CLI profile
- Project buckets and seed data declared in `.locals3.json` at the project root
- Iceberg REST catalog settings: enable/disable and warehouse location
- Copy Connection As...: PyIceberg `.pyiceberg.yaml`, Spark Iceberg catalog properties and DuckDB Iceberg `ATTACH`
- `.locals3.json` editing: JSON Schema completion and validation, invalid bucket name errors, completion and navigation
  of seed local paths, and a file icon
- Sync `.locals3.json` from the Project view popup menu

