# onnxruntime-builder

VOICEVOX COREで利用するonnxruntimeのビルドを行うリポジトリ

## ビルド

[`build`ワークフロー]をworkflow_dispatchで起動。

### WebAssembly

WebAssembly向けには、Emscriptenのサイドモジュール（`-sSIDE_MODULE=2`）をビルドし、他のOSと同様に動的ライブラリとして配布する。メインモジュールから`dlopen`して使う。

SIMDとスレッド対応を有効にしてビルドしている。メインモジュールは以下の条件でビルドする必要がある。

- Emscriptenのバージョンが[`build`ワークフロー]の`WASM_EMSDK_VERSION`と一致する
- `-fwasm-exceptions`を指定する
- `-pthread`を指定する（実行時にCOOP/COEPヘッダがなくてもシングルスレッドで動作する）

## Lint

[mise](https://mise.jdx.dev/)でツールをインストールし、チェックを実行する。

```sh
mise install --locked
mise run lint
```

`mise run fmt`でフォーマットする。

## リリース

1. [`build`ワークフロー]を`release=true`で起動してdraft releaseを作成。
2. releaseのdraftを解除する。

## 再リリース

1. リリースのときと同様、[`build`ワークフロー]を`release=true`で起動してdraft releaseを作成。
   補足: 作成したdraft releaseをブラウザで開くと、"Target"は"Tag"が指すコミット、すなわち古いリリースのコミットになってしまっているように見える。しかしそれはブラウザでの見た目のみであり、実際には`target_commitish`はちゃんと`tag_name`とは別個に設定されている。
2. 古いリリースをdraft化。
3. 古いタグを削除。
4. リリースのときと同様、releaseのdraftを解除する。
5. 問題なさそうであれば、2.でdraft化した古いリリースを削除する。

[`build`ワークフロー]: https://github.com/VOICEVOX/onnxruntime-builder/actions/workflows/build.yml
