# ame-tajikara

Read and set the power profile from the command line.

電源プロファイル(省電力・バランス・高性能)を読む・変える小さなコマンド(powerprofilesctl の代わり)。

- 動くところ: Linux(glibc / musl)
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-tajikara: 電源プロファイルを読む / 変える(powerprofilesctl の代わり)。
名前は力の神、天手力男神(あめのたぢからお)から。

  ame-tajikara                 今のプロファイル(power-saver / balanced / performance)を 1 行
  ame-tajikara set <名前>      変える(power-saver・balanced・performance)
  ame-tajikara restore         最後に set したプロファイルに戻す(ログインのとき)

power-profiles-daemon に D-Bus で直接たずねる(新しい名前 org.freedesktop.UPower.PowerProfiles、無ければ古い net.hadess.PowerProfiles)。
set したものは $XDG_STATE_HOME/ame-shell/power に覚える(デーモンが起動のたびに別のものに戻すことがあるので)。
終了コード: 0 できた / 1 デーモンが無い・変えられない / 2 使い方の誤り
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-tajikara-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-tajikara.git && cd ame-tajikara
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-tajikara
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 開発用のパッケージ: Debian・Ubuntu: libdbus-1-dev pkgconf / Fedora: dbus-devel / Alpine: dbus-dev pkgconf / FreeBSD: dbus pkgconf

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-tajikara
```

```zig
const dep = b.dependency("ame-tajikara", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-tajikara")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("ame-tajikara", dep.module("ame-tajikara")); // 中の部品(paths)を @import("ame-tajikara") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-tajikara.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
