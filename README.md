# Keepsake

[![Package Version](https://img.shields.io/hexpm/v/keepsake?style=for-the-badge&color=75618E)](https://hex.pm/packages/keepsake)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fkeepsake.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://keepsake.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/thehotspur/keepsake/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/thehotspur/keepsake/actions/workflows/test.yml)

Keep uploaded files under keys your application chooses, on local disk or
in an S3-compatible bucket. Every store takes ownership of the file it is
given, never overwrites a key, and refuses keys that could reach outside it.

## Installation

```sh
pooka add keepsake
```

## Usage

```pooka
module main

import keepsake
import pooka/file

main() {
  let covers: keepsake.Store = keepsake.Local("storage/covers")
  let assert Ok(Nil) = file.write("upload.tmp", "a picture")

  let assert Ok(Nil) = covers.put("cover-1", "upload.tmp")
  assert covers.read("cover-1") == Ok(<<"a picture":utf8>>)
  let assert Ok(Nil) = covers.delete("cover-1")
}
```

`keepsake/s3.Bucket(endpoint, region, bucket, access_key, secret_key)` is a
`keepsake.Store` too, for Amazon S3, MinIO, R2 and other compatible services.

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
