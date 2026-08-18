# Changelog

## 0.29.2 (2026-08-18)

Full Changelog: [v0.29.1...v0.29.2](https://github.com/cjavdev/spotted-java/compare/v0.29.1...v0.29.2)

### Chores

* **internal:** codegen related update ([126cbc6](https://github.com/cjavdev/spotted-java/commit/126cbc65a8e0c719a9ffc75b1d96a4c1f12f72e1))

## 0.29.1 (2026-08-14)

Full Changelog: [v0.29.0...v0.29.1](https://github.com/cjavdev/spotted-java/compare/v0.29.0...v0.29.1)

### Bug Fixes

* **docs:** link the javadoc badge so the version stays current after release ([a137fac](https://github.com/cjavdev/spotted-java/commit/a137facbfcba87846ab2ca37aa7ffd6a0a887a39))


### Chores

* **internal:** codegen related update ([c5f5d41](https://github.com/cjavdev/spotted-java/commit/c5f5d414e5d18703ddb28122fe9b042a2048b239))

## 0.29.0 (2026-07-18)

Full Changelog: [v0.28.0...v0.29.0](https://github.com/cjavdev/spotted-java/compare/v0.28.0...v0.29.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([a5ab28b](https://github.com/cjavdev/spotted-java/commit/a5ab28b6ab95b79eef61a7611faf79ea360aee21))

## 0.28.0 (2026-05-30)

Full Changelog: [v0.27.0...v0.28.0](https://github.com/cjavdev/spotted-java/compare/v0.27.0...v0.28.0)

### Features

* **api:** api update ([6e74178](https://github.com/cjavdev/spotted-java/commit/6e741783090ef84bb7004fcd83310c801c6c63d4))


### Chores

* redact api-key headers in debug logs ([e170a6a](https://github.com/cjavdev/spotted-java/commit/e170a6a55e95e0ca31607a5347f2b9f2968606b2))

## 0.27.0 (2026-05-07)

Full Changelog: [v0.26.0...v0.27.0](https://github.com/cjavdev/spotted-java/compare/v0.26.0...v0.27.0)

### Features

* **client:** improve logging ([e54f4a9](https://github.com/cjavdev/spotted-java/commit/e54f4a9cac9540cfad3357061e4eee78263a4f24))

## 0.26.0 (2026-05-06)

Full Changelog: [v0.25.0...v0.26.0](https://github.com/cjavdev/spotted-java/compare/v0.25.0...v0.26.0)

### Features

* **client:** support proxy authentication ([d802857](https://github.com/cjavdev/spotted-java/commit/d8028570b1e07af071b5da448a862d6d60485299))


### Performance Improvements

* **client:** create one json mapper ([4fe7427](https://github.com/cjavdev/spotted-java/commit/4fe74271d52db7a5716dbb5af83bed9a6cbb4d25))


### Chores

* remove duplicated dokka setup ([9329e93](https://github.com/cjavdev/spotted-java/commit/9329e935fbe6c69f725c155b1fccb53243ea5d60))

## 0.25.0 (2026-05-05)

Full Changelog: [v0.24.0...v0.25.0](https://github.com/cjavdev/spotted-java/compare/v0.24.0...v0.25.0)

### Features

* **client:** more robust error parsing ([4d371cc](https://github.com/cjavdev/spotted-java/commit/4d371ccaffb729f6ac78fe40cb75f51a772080f8))


### Documentation

* clarify forwards compat behavior ([eaea554](https://github.com/cjavdev/spotted-java/commit/eaea55451a917021ed88c8626f63ae58208a0893))

## 0.24.0 (2026-04-28)

Full Changelog: [v0.23.3...v0.24.0](https://github.com/cjavdev/spotted-java/compare/v0.23.3...v0.24.0)

### Features

* support setting headers via env ([9178566](https://github.com/cjavdev/spotted-java/commit/91785660721dac4ce9d927d010bcac9e3aed596b))

## 0.23.3 (2026-03-31)

Full Changelog: [v0.23.2...v0.23.3](https://github.com/cjavdev/spotted-java/compare/v0.23.2...v0.23.3)

### Chores

* **ci:** skip lint on metadata-only changes ([470385d](https://github.com/cjavdev/spotted-java/commit/470385d618d9470d1dc167ce3917de1a24b7c9fd))
* **internal:** bump ktfmt ([c177251](https://github.com/cjavdev/spotted-java/commit/c1772515021e8472cf5b13a793dcccab8b049521))
* **internal:** update gitignore ([3aff8e7](https://github.com/cjavdev/spotted-java/commit/3aff8e7916988b6fda860768021dc997978a4be5))

## 0.23.2 (2026-03-18)

Full Changelog: [v0.23.1...v0.23.2](https://github.com/cjavdev/spotted-java/compare/v0.23.1...v0.23.2)

### Bug Fixes

* **client:** allow updating header/query affecting fields in `toBuilder()` ([f9218dd](https://github.com/cjavdev/spotted-java/commit/f9218ddf23e89c9f6fdaadb5ac36eb273d948fe1))


### Chores

* **internal:** tweak CI branches ([4fd0405](https://github.com/cjavdev/spotted-java/commit/4fd0405131f4b1b3ca1cd221711cfe17bc1535ea))
* **internal:** update retry delay tests ([37b1470](https://github.com/cjavdev/spotted-java/commit/37b1470c63931c12dc23bde3205bd21d3537838e))

## 0.23.1 (2026-03-11)

Full Changelog: [v0.23.0...v0.23.1](https://github.com/cjavdev/spotted-java/compare/v0.23.0...v0.23.1)

### Bug Fixes

* **client:** incorrect `Retry-After` parsing ([6154a05](https://github.com/cjavdev/spotted-java/commit/6154a0577ba7e81d5467d96519dd4a8f10de0722))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([2271698](https://github.com/cjavdev/spotted-java/commit/22716988f78b43e5658fb095cec3a426f3961acd))
* **internal:** bump palantir-java-format ([0b65906](https://github.com/cjavdev/spotted-java/commit/0b65906ae3b97453d00771e880e54763d8d9f139))
* **internal:** codegen related update ([27394f5](https://github.com/cjavdev/spotted-java/commit/27394f5b54561251f4ce8d272f0360ac85cec1b9))
* update placeholder string ([0416635](https://github.com/cjavdev/spotted-java/commit/04166351c1fb038518d9c5e14a19271d2aeb1490))

## 0.23.0 (2026-03-06)

Full Changelog: [v0.22.1...v0.23.0](https://github.com/cjavdev/spotted-java/compare/v0.22.1...v0.23.0)

### Features

* **api:** api update ([c285429](https://github.com/cjavdev/spotted-java/commit/c285429bcd13d9d3bce205070420af77569b82af))


### Chores

* **internal:** expand imports ([4c60ad9](https://github.com/cjavdev/spotted-java/commit/4c60ad9fdf75dfeb14347c050d740cbafef2e907))

## 0.22.1 (2026-02-24)

Full Changelog: [v0.22.0...v0.22.1](https://github.com/cjavdev/spotted-java/compare/v0.22.0...v0.22.1)

### Bug Fixes

* set Accept header in more places ([f9497a4](https://github.com/cjavdev/spotted-java/commit/f9497a40c37a6367ccdc0b537a8da8b300e04d68))


### Chores

* drop apache dependency ([c5bad38](https://github.com/cjavdev/spotted-java/commit/c5bad384997fbff159bfefc4af810e6b971c7234))
* **internal:** remove mock server code ([1018176](https://github.com/cjavdev/spotted-java/commit/101817646ea17a5dba2272282efb5f58105a9418))
* make `Properties` more resilient to `null` ([3947102](https://github.com/cjavdev/spotted-java/commit/3947102097ab1919fad4b478a1c0e937f4fff5f9))
* update mock server docs ([bf2bee0](https://github.com/cjavdev/spotted-java/commit/bf2bee0d08562b70cb548f5d9fee19eaf3d662f8))

## 0.22.0 (2026-02-19)

Full Changelog: [v0.21.0...v0.22.0](https://github.com/cjavdev/spotted-java/compare/v0.21.0...v0.22.0)

### Features

* **client:** add connection pooling option ([c5d3a59](https://github.com/cjavdev/spotted-java/commit/c5d3a59a4dc7ade42501c0f2dcb72de3368df967))


### Chores

* **internal:** make `OkHttp` constructor internal ([9c9abc9](https://github.com/cjavdev/spotted-java/commit/9c9abc92022927b0b23c2800fbfbcb63ac48e100))
* **internal:** update `TestServerExtension` comment ([ffa7c12](https://github.com/cjavdev/spotted-java/commit/ffa7c1230d1f861cfd237d6e178551abe7d35995))

## 0.21.0 (2026-02-14)

Full Changelog: [v0.20.0...v0.21.0](https://github.com/cjavdev/spotted-java/compare/v0.20.0...v0.21.0)

### Features

* **api:** api update ([918a416](https://github.com/cjavdev/spotted-java/commit/918a4167dfc6ab72efba56de1829e4d06c545898))

## 0.20.0 (2026-02-12)

Full Changelog: [v0.19.0...v0.20.0](https://github.com/cjavdev/spotted-java/compare/v0.19.0...v0.20.0)

### Features

* **api:** api update ([02eef57](https://github.com/cjavdev/spotted-java/commit/02eef57119e210d6435a8f1657c20d1b4147eb5a))

## 0.19.0 (2026-02-10)

Full Changelog: [v0.18.0...v0.19.0](https://github.com/cjavdev/spotted-java/compare/v0.18.0...v0.19.0)

### Features

* **api:** api update ([89f8772](https://github.com/cjavdev/spotted-java/commit/89f877223411e3f19ccd5d5848e59e94abc7bff8))

## 0.18.0 (2026-02-08)

Full Changelog: [v0.17.2...v0.18.0](https://github.com/cjavdev/spotted-java/compare/v0.17.2...v0.18.0)

### Features

* **api:** api update ([2b43722](https://github.com/cjavdev/spotted-java/commit/2b4372274c56bacaef19a0ab046f0be1a05ba4a6))


### Chores

* **internal:** allow passing args to `./scripts/test` ([f3728b6](https://github.com/cjavdev/spotted-java/commit/f3728b6cfd0731b0fb268f90e7b44e680b3c2341))
* **internal:** upgrade AssertJ ([81945b3](https://github.com/cjavdev/spotted-java/commit/81945b3248a414265b396c870bdbebee29ee6b12))

## 0.17.2 (2026-01-29)

Full Changelog: [v0.17.1...v0.17.2](https://github.com/cjavdev/spotted-java/compare/v0.17.1...v0.17.2)

### Bug Fixes

* **docs:** fix mcp installation instructions for remote servers ([5a2d593](https://github.com/cjavdev/spotted-java/commit/5a2d59320ee7f7ba659b5964c28045e6a5068e3c))


### Chores

* **ci:** upgrade `actions/github-script` ([2a075b1](https://github.com/cjavdev/spotted-java/commit/2a075b1665a9806ccd8e4b02b4ee760485f506fc))

## 0.17.1 (2026-01-23)

Full Changelog: [v0.17.0...v0.17.1](https://github.com/cjavdev/spotted-java/compare/v0.17.0...v0.17.1)

### Bug Fixes

* **client:** preserve time zone in lenient date-time parsing ([a2f1e0e](https://github.com/cjavdev/spotted-java/commit/a2f1e0e856dbc43760a1bfd74c331e8d40946573))


### Chores

* **internal:** correct cache invalidation for `SKIP_MOCK_TESTS` ([8c9e566](https://github.com/cjavdev/spotted-java/commit/8c9e566f0a03d9bd47aef395598409eadc783dc7))

## 0.17.0 (2026-01-22)

Full Changelog: [v0.16.2...v0.17.0](https://github.com/cjavdev/spotted-java/compare/v0.16.2...v0.17.0)

### Features

* **client:** send `X-Stainless-Kotlin-Version` header ([b5902ef](https://github.com/cjavdev/spotted-java/commit/b5902efcfbe55984d45b7234d4ee04c9facbf28a))


### Chores

* **internal:** update maven repo doc to include authentication ([f25d93a](https://github.com/cjavdev/spotted-java/commit/f25d93aee442dfe4416300cd1f210e3a07493c49))

## 0.16.2 (2026-01-17)

Full Changelog: [v0.16.1...v0.16.2](https://github.com/cjavdev/spotted-java/compare/v0.16.1...v0.16.2)

### Bug Fixes

* **client:** fully respect max retries ([9b1a513](https://github.com/cjavdev/spotted-java/commit/9b1a513a71298dd885575344a6dbc1927708c423))
* **client:** send retry count header for max retries 0 ([9b1a513](https://github.com/cjavdev/spotted-java/commit/9b1a513a71298dd885575344a6dbc1927708c423))


### Chores

* **ci:** upgrade `actions/setup-java` ([3f26d00](https://github.com/cjavdev/spotted-java/commit/3f26d00d222513946a2d6f611cbd4fabf8e578e7))
* **internal:** depend on packages directly in example ([9b1a513](https://github.com/cjavdev/spotted-java/commit/9b1a513a71298dd885575344a6dbc1927708c423))
* **internal:** update `actions/checkout` version ([3163aa2](https://github.com/cjavdev/spotted-java/commit/3163aa26162da0e70533092318c81bbebba754df))

## 0.16.1 (2026-01-17)

Full Changelog: [v0.16.0...v0.16.1](https://github.com/cjavdev/spotted-java/compare/v0.16.0...v0.16.1)

### Bug Fixes

* **client:** disallow coercion from float to int ([3ac5055](https://github.com/cjavdev/spotted-java/commit/3ac505510657ce07fcf3416d41b870fc10cae501))
* date time deserialization leniency ([3277c9b](https://github.com/cjavdev/spotted-java/commit/3277c9b5cf1b4df4ae588b5e6ec658866042d377))


### Chores

* **internal:** clean up maven repo artifact script and add html documentation to repo root ([d940488](https://github.com/cjavdev/spotted-java/commit/d940488f8219d5c0bb62be99c6a3016af56e06c2))
* **internal:** improve maven repo docs ([10e72e8](https://github.com/cjavdev/spotted-java/commit/10e72e80c756bdc5d55325faf59178494986697e))
* test on Jackson 2.14.0 to avoid encountering FasterXML/jackson-databind[#3240](https://github.com/cjavdev/spotted-java/issues/3240) in tests ([3277c9b](https://github.com/cjavdev/spotted-java/commit/3277c9b5cf1b4df4ae588b5e6ec658866042d377))

## 0.16.0 (2026-01-15)

Full Changelog: [v0.15.0...v0.16.0](https://github.com/cjavdev/spotted-java/compare/v0.15.0...v0.16.0)

### Features

* **api:** manual updates ([cf4837e](https://github.com/cjavdev/spotted-java/commit/cf4837ed70ffc9c06fcfd5b25b2b54ff211c9633))
* **api:** manual updates ([59ae7dd](https://github.com/cjavdev/spotted-java/commit/59ae7dda9b8877b9aea42c78019e2f163d292a00))
* **api:** turn off oauth ([59c2a6b](https://github.com/cjavdev/spotted-java/commit/59c2a6b079b292b3da5c65a51d45e4dde7847a3f))


### Chores

* remove custom code ([7e3131d](https://github.com/cjavdev/spotted-java/commit/7e3131dfa2079260a6fb3229f2f85ad57f5eb53e))

## 0.15.0 (2026-01-14)

Full Changelog: [v0.14.0...v0.15.0](https://github.com/cjavdev/spotted-java/compare/v0.14.0...v0.15.0)

### Features

* **api:** api update ([76aaea6](https://github.com/cjavdev/spotted-java/commit/76aaea637575a1b4f9237cc2cc78e610da06bb48))


### Chores

* **internal:** support uploading Maven repo artifacts to stainless package server ([ee3c19c](https://github.com/cjavdev/spotted-java/commit/ee3c19cc878b4204733f66cde367a54bb7bf64f4))

## 0.14.0 (2026-01-09)

Full Changelog: [v0.13.0...v0.14.0](https://github.com/cjavdev/spotted-java/compare/v0.13.0...v0.14.0)

### Features

* **client:** allow configuring dispatcher executor service ([5190d0b](https://github.com/cjavdev/spotted-java/commit/5190d0bdd854ac4ffdc8942816de0b2cced8a1e8))

## 0.13.0 (2026-01-06)

Full Changelog: [v0.12.0...v0.13.0](https://github.com/cjavdev/spotted-java/compare/v0.12.0...v0.13.0)

### Features

* **api:** manual updates ([1eb7699](https://github.com/cjavdev/spotted-java/commit/1eb7699e6ef230a093f3517fb3ccf6f817776c72))
* **client:** add `HttpRequest#url()` method ([e082850](https://github.com/cjavdev/spotted-java/commit/e082850144d45edf3328ae2a96eff57deca2bd10))


### Documentation

* prominently feature MCP server setup in root SDK readmes ([aca35ea](https://github.com/cjavdev/spotted-java/commit/aca35ea764f389c60a0fe1d8afc480c58400feb9))

## 0.12.0 (2026-01-05)

Full Changelog: [v0.11.0...v0.12.0](https://github.com/cjavdev/spotted-java/compare/v0.11.0...v0.12.0)

### Features

* **api:** manual updates ([f996668](https://github.com/cjavdev/spotted-java/commit/f996668c191ad53918317b1397545696deed68cc))

## 0.11.0 (2025-12-18)

Full Changelog: [v0.10.0...v0.11.0](https://github.com/cjavdev/spotted-java/compare/v0.10.0...v0.11.0)

### Features

* **api:** manual updates ([09c391a](https://github.com/cjavdev/spotted-java/commit/09c391a773cb639781c813493721405c1ad80aeb))

## 0.10.0 (2025-12-16)

Full Changelog: [v0.9.0...v0.10.0](https://github.com/cjavdev/spotted-java/compare/v0.9.0...v0.10.0)

### Features

* **api:** manual updates ([0f3368b](https://github.com/cjavdev/spotted-java/commit/0f3368bb818c50bc6b49a293fea98ad543ae7c88))

## 0.9.0 (2025-12-16)

Full Changelog: [v0.8.0...v0.9.0](https://github.com/cjavdev/spotted-java/compare/v0.8.0...v0.9.0)

### Features

* **api:** manual updates ([7d0a0de](https://github.com/cjavdev/spotted-java/commit/7d0a0de27406d1f76dba486b9465208de8b28d2d))
* **api:** manual updates ([82be9ae](https://github.com/cjavdev/spotted-java/commit/82be9ae1704f57eb2be64578249b25a5ad660eda))

## 0.8.0 (2025-12-10)

Full Changelog: [v0.7.0...v0.8.0](https://github.com/cjavdev/spotted-java/compare/v0.7.0...v0.8.0)

### Features

* **api:** manual updates ([6bdd51e](https://github.com/cjavdev/spotted-java/commit/6bdd51e00dd113b67d6257df3924895cb4d582e1))

## 0.7.0 (2025-12-10)

Full Changelog: [v0.6.0...v0.7.0](https://github.com/cjavdev/spotted-java/compare/v0.6.0...v0.7.0)

### Features

* **api:** manual updates ([18adeb9](https://github.com/cjavdev/spotted-java/commit/18adeb9bb2584c966ea8237ed3ce644d6888a465))
* **api:** manual updates ([d91a64f](https://github.com/cjavdev/spotted-java/commit/d91a64fa7745b4eb442a4b72022be5979d05ff9b))

## 0.6.0 (2025-12-10)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/cjavdev/spotted-java/compare/v0.5.0...v0.6.0)

### Features

* **api:** manual updates ([13eea9f](https://github.com/cjavdev/spotted-java/commit/13eea9f696132c37e3f4c76e7577d748f27046a4))

## 0.5.0 (2025-12-05)

Full Changelog: [v0.4.1...v0.5.0](https://github.com/cjavdev/spotted-java/compare/v0.4.1...v0.5.0)

### Features

* **api:** Update readme titles. ([e9add14](https://github.com/cjavdev/spotted-java/commit/e9add14d8621dd866eb0ddd4952dab3b48e70565))


### Documentation

* remove `$` for better copy-pasteabality ([2f880a6](https://github.com/cjavdev/spotted-java/commit/2f880a6a6a6ba685bbf59f636fc9fef6084d9a9f))

## 0.4.1 (2025-11-27)

Full Changelog: [v0.4.0...v0.4.1](https://github.com/cjavdev/spotted-java/compare/v0.4.0...v0.4.1)

### Bug Fixes

* **client:** cancel okhttp call when future cancelled ([200488c](https://github.com/cjavdev/spotted-java/commit/200488c10ff09dff8b6175af3074d4726d1a96b0))

## 0.4.0 (2025-11-26)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/cjavdev/spotted-java/compare/v0.3.0...v0.4.0)

### Features

* **api:** manual updates ([31e76a2](https://github.com/cjavdev/spotted-java/commit/31e76a207d9a66b9124cc68d027b8b31b854e329))
* **api:** manual updates ([02760f5](https://github.com/cjavdev/spotted-java/commit/02760f55e1959a91399211375706b03611d97e4f))

## 0.3.0 (2025-11-20)

Full Changelog: [v0.2.1...v0.3.0](https://github.com/cjavdev/spotted-java/compare/v0.2.1...v0.3.0)

### Features

* **api:** manual updates ([1ab98ad](https://github.com/cjavdev/spotted-java/commit/1ab98ad62bedd6bbe114f4ff21b3a00a57ffe667))
* **api:** manual updates ([04d026f](https://github.com/cjavdev/spotted-java/commit/04d026ff0a35f4e989017632d03c635dde661679))
* **api:** manual updates ([ac12594](https://github.com/cjavdev/spotted-java/commit/ac12594f2b3feda1ce234abb9a61b7e4b99956cb))
* **api:** manual updates ([8bf54bc](https://github.com/cjavdev/spotted-java/commit/8bf54bc582d86ad73ecfe05d1f5e1193a22c78e6))
* **api:** manual updates ([ad18adc](https://github.com/cjavdev/spotted-java/commit/ad18adc54d187530f26c08f4b0c5de03f44e6faf))
* **api:** manual updates ([3a645c1](https://github.com/cjavdev/spotted-java/commit/3a645c1e9cfebf5b00e962ec69f0941dca6caa53))
* **api:** rename public to published for java ([943df93](https://github.com/cjavdev/spotted-java/commit/943df9378aefcd9cc829d059cc84d3dda7323835))
* **api:** update kotlin maven config ([0612d76](https://github.com/cjavdev/spotted-java/commit/0612d767d42a8dafc33cb8b43cf0edc0f7e38636))

## 0.2.1 (2025-11-19)

Full Changelog: [v0.2.0...v0.2.1](https://github.com/cjavdev/spotted-java/compare/v0.2.0...v0.2.1)

## 0.2.0 (2025-11-19)

Full Changelog: [v0.1.0...v0.2.0](https://github.com/cjavdev/spotted-java/compare/v0.1.0...v0.2.0)

### Features

* **api:** add portal to Stainless config for java ([03d4749](https://github.com/cjavdev/spotted-java/commit/03d474904d990a7a0d3e1ad99f1e83cd05634325))

## 0.1.0 (2025-11-19)

Full Changelog: [v0.0.1...v0.1.0](https://github.com/cjavdev/spotted-java/compare/v0.0.1...v0.1.0)

### Features

* **api:** add mode constants ([6bed97d](https://github.com/cjavdev/spotted-java/commit/6bed97dad82bf404f58bbef41961ae30d94559b9))
* **api:** Adds custom helper for datetime conversion ([6f8746b](https://github.com/cjavdev/spotted-java/commit/6f8746b57089aff7f7e4ddca9072c064f1d5ec51))
* **api:** manual updates ([1df8f2b](https://github.com/cjavdev/spotted-java/commit/1df8f2b71ccb278ad169d349699e36ab7428db77))
* **api:** manual updates ([73efe56](https://github.com/cjavdev/spotted-java/commit/73efe563e7e086aa06384d89fdc91239de21b0c6))
* **api:** manual updates ([2d8abd7](https://github.com/cjavdev/spotted-java/commit/2d8abd75badb360c21d5145bc55dc28d9a8f7c10))
* **api:** manual updates ([f4eb100](https://github.com/cjavdev/spotted-java/commit/f4eb1006a5955d686f7b88c9b087b75496e78607))
* **api:** manual updates ([b37b1b3](https://github.com/cjavdev/spotted-java/commit/b37b1b3c8b47277cf6e186a5bb5c142ef0be8cac))
* **api:** manual updates ([8c1b97c](https://github.com/cjavdev/spotted-java/commit/8c1b97c1dfe80670c61d3bba991dc4052b2c1c6a))
* **api:** manual updates ([855aa90](https://github.com/cjavdev/spotted-java/commit/855aa90903fc83b283356a1c89c5bb0593823f73))
* **api:** manual updates ([5b8d44a](https://github.com/cjavdev/spotted-java/commit/5b8d44aee78b230ceb083fb246fe671398978d29))
* **api:** manual updates ([3e77cc2](https://github.com/cjavdev/spotted-java/commit/3e77cc2d5e2318ad3d324ca68ff95984b33542c2))
* **api:** manual updates ([47567a0](https://github.com/cjavdev/spotted-java/commit/47567a0c96aa7095aa8cd5860f673bea3b025d81))
* **api:** manual updates ([d7e63b1](https://github.com/cjavdev/spotted-java/commit/d7e63b13796281b0cf4a4df8a4ae44516fa5aacb))
* **api:** manual updates ([5b4bab3](https://github.com/cjavdev/spotted-java/commit/5b4bab3038f51cf8475f2f938e0ce530e82fc81a))
* **api:** manual updates ([4343c2b](https://github.com/cjavdev/spotted-java/commit/4343c2bcec48d9f0de4909757eb4bd2ce7f4877b))
* **api:** manual updates ([bf25af1](https://github.com/cjavdev/spotted-java/commit/bf25af1edb7a6c3d3c7927500a314850562b9622))
* **api:** manual updates ([7238f62](https://github.com/cjavdev/spotted-java/commit/7238f62473a8cf59460c9ff86eecdac61694d7f5))


### Bug Fixes

* **client:** multi-value header serialization ([04f7502](https://github.com/cjavdev/spotted-java/commit/04f75028db2a0b39b5949f4410e8cebb07f65a6e))


### Chores

* configure new SDK language ([4ae89a0](https://github.com/cjavdev/spotted-java/commit/4ae89a0226876250e01187aeebc3cc94b7d656a7))
* update SDK settings ([82c17a5](https://github.com/cjavdev/spotted-java/commit/82c17a592f92fa7796a9ddd3dfa0a8a5573f06c8))
