+++
path = "2026/12/18/crates-io-api-crate-versions"
title = "crates.io: API changes for crate versions"
authors = ["Tobias Bieniek"]

[taxonomies]
tags = ["crates.io"]

[extra]
team = "the crates.io team"
team_url = "https://www.rust-lang.org/governance/teams/crates-io"
+++

## TL;DR

- On **2027-02-01**, `GET /api/v1/crates/{name}` will stop returning versions, keywords and categories by default.
- On the same day, `GET /api/v1/crates/{name}/versions` will always be paginated, with 10 versions per page by default.
- **API clients that ignore `meta.next_page` will silently miss versions after this change.**
- If you need the list of versions of a crate, consider using the [sparse index](https://doc.rust-lang.org/cargo/reference/registry-index.html) instead, which has no rate limits.
- `cargo` does not use these endpoints and is unaffected.

## What is changing?

`GET /api/v1/crates/{name}` currently returns everything we know about a crate, unless the `include` query parameter asks for something more specific. After the change, the default response will be the same as for `?include=downloads` today:

- The `versions`, `keywords` and `categories` fields will be `null`, both at the top level and inside the `crate` object. Our [OpenAPI description](https://crates.io/api/openapi.json) already declares these fields as nullable. All other fields of the `crate` object, like `max_version` and `default_version`, stay the same.
- `?include=keywords`, `?include=categories` and `?include=default_version` will keep working.
- `?include=versions` and `?include=full` will return a "400 Bad Request" error that points to the `/versions` endpoint.

`GET /api/v1/crates/{name}/versions` currently returns all versions at once, unless the `per_page` query parameter is used. After the change, requests without `per_page` will return only the first 10 versions. The maximum stays at 100 versions per page.

## Why change it?

Traffic and server load on crates.io have increased significantly over the past few years, and `GET /api/v1/crates/{name}` is our busiest API endpoint, with roughly 62 million requests per week.

By default, this endpoint returns every version of a crate, including the full feature list of each version. Several crates have hundreds of versions by now, and that number will only keep increasing. For some of them, the response is already several megabytes in size, even if the client only needs the basic crate metadata, which fits into about 1 kB.

Returning only the basic metadata by default and paginating the list of versions keeps these responses small, no matter how many versions a crate has. This helps us keep the crates.io API fast and reliable as the ecosystem continues to grow.

## How to migrate?

**If you need the versions of a crate, try the [sparse index](https://doc.rust-lang.org/cargo/reference/registry-index.html) first.** It has all versions of a crate in a single file, including their dependencies, features, checksums, yanked status, minimum supported Rust version and publish time. For example, the data for `serde` is available at <https://index.crates.io/se/rd/serde>. The index has no rate limits, and `cargo` uses it too.

If you need data that is not in the index, such as download counts, licenses or crate descriptions, you can keep using the API. What you need to do depends on the data that you are using:

- **Crate metadata only**, including `max_version` or `default_version`: You don't need to change your requests. If your client parses the `versions`, `keywords` or `categories` fields, make sure that it accepts `null` for them, or stop parsing them if you don't use them.
- **Keywords or categories**: Request them explicitly, for example with `?include=keywords,categories,downloads`.
- **Details of the default version**: Use `?include=default_version`, or request a specific version from `GET /api/v1/crates/{name}/{version}`.
- **All versions**: If the index does not have the data you need, use `GET /api/v1/crates/{name}/versions?per_page=100` and keep following `meta.next_page` until it is `null`. Note that `meta.next_page` only contains the query string for the next page, not the full URL. Each page counts as a separate request, so please stick to the limit of 1 request per second from our [data access policy](https://crates.io/data-access).

All of these options already work today, so you can migrate your API clients before the change takes effect. If you don't know which data source is best suited for you, take a look at [the crates.io data access page](https://crates.io/data-access).

If you want to follow the progress on these changes, you can subscribe to the [tracking issue](https://github.com/rust-lang/crates.io/issues/15347). If you have questions or if this change causes problems for you, please let us know there or on Zulip ([#t-crates-io](https://rust-lang.zulipchat.com/#narrow/channel/318791-t-crates-io)).
