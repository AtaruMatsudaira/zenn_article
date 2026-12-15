---
title: "Unity エンジニアがチラ裏スクリプトこそ C#/.NET で書くべき理由"
emoji: "🦀"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["csharp", "dotnet", "unity", "AI"]
published: false
---

# 初めに

この記事は [QualiArts アドベントカレンダー 2026](https://qiita.com/advent-calendar/2026/qualiarts)の 15 日目です。

# 前書き

皆さんの手元には、チラ裏スクリプトはありますか？

ここでいうチラ裏スクリプトとは、プロダクトそのものには乗らない、普段の機能開発を補助するためのスクリプトのことです。

- git やチケット管理ツール、データベースなどの外部ツールと連携して、ちょっとした情報をまとめる
- 手元にあるデータをちょっと調べる、集計する

くらいのものをイメージしてもらえればと思います。
最近だと、Codex や Claude Code などのコーディングエージェントに渡すハーネスとして書くことも増えてきました。

コーディングエージェントのおかげで、こういったスクリプトを書くコストはほぼゼロになりました。
その結果、チラ裏スクリプトは爆増しているのですが、気が付くと Python / Ruby / Shell / JS などで書かれていて、言語がバラバラになりがちです。

私は 2023 年に「C#でShell芸人を目指す」という記事を書き、C# でスクリプトを書くことをおすすめしました。

https://zenn.dev/matsuataru/articles/csharp_shell_comedian_adcal_2023

あれから 3 年が経ち、.NET 10 の file-based app の登場やコーディングエージェントの普及によって、C# でチラ裏スクリプトを書く理由はさらに増えたと感じています。

本記事では、**Unity エンジニアなら、チラ裏スクリプトの第一候補に C#/.NET を置こう**という話をしていきます。

※本稿では、Claude Code や Codex のような開発支援の AI エージェントを指して、以降 `コーディングエージェント` と呼びます。

# チラ裏スクリプトの言語選定で重視すること

チラ裏スクリプトは書き捨てのつもりで書き始めることがほとんどです。
しかし、便利なものほど気が付けばチームで使われ始め、何年も生き残り、秘伝のタレになっていきます。

そして、チーム間の異動などによって書いた人がいなくなると誰も直せなくなる、というのはあるあるだと思います。

コーディングエージェントが書いてくれるようになった今でも、この問題は変わりません。
むしろ、書くのはコーディングエージェントでも、レビューして、壊れたときに直す責任は人間に残ります。
そのため、「書きやすさ」よりも「読みやすさ」「直しやすさ」「壊れにくさ」の比重が上がっていると感じます。

そこで、本記事では次の 4 つの軸で考えていきます。

| 軸             | 問い                                                           |
| -------------- | -------------------------------------------------------------- |
| 書き始めやすさ | 1 ファイルでサクッと書き始められるか                           |
| 可読性・保守性 | チームメンバーが読めて直せるか                                 |
| 安全性         | コーディングエージェントが書いたコードを低コストで検証できるか |
| 資産の再利用   | Unity 側のコードを使えるか                                     |

# C#/.NET で書くメリット

## Unity エンジニア全員が読めて直せる言語

当たり前の話ですが、Unity エンジニアは全員が日常的に C# を書いています。
つまり、C# はエンジニアの間で一番レビューしやすく、一番直しやすい言語です。

一方で、Python で書かれたツールは、

- 書いた人しか中身がわからない
- venv や pip まわりの環境構築でつまずく

といったことが起きがちです。

コーディングエージェントに書かせる場合、**出てきたコードを人間が自信を持ってレビューできるか**がとても重要になります。
普段書いていない言語だと、パッと見て正しそうに見えても、本当に正しいかを判断するのは難しいです。

また、言語を揃えることで、Rider や VS Code といったエディタ、フォーマッタ、コーディング規約なども Unity 側と共通化できます。

チラ裏であっても、ある程度はチームの共通言語で書いておくのが良いと考えています。

## Unity 側のコードの流用

csproj の `Compile Include` と `Link` を使うと、Unity プロジェクト内の .cs ファイルをそのまま参照できます。

```xml
<ItemGroup>
  <Compile Include="../../Assets/Sample/Runtime/Parser/*.cs" Link="Shared/Parser/%(Filename)%(Extension)" />
</ItemGroup>
```

これにより、例えば次のようなことができます。

- Unity に依存しないロジック（バイナリのパーサ、差分計算、データモデルなど）を CLI からも呼ぶ
- Protobuf などの自動生成コード（enum 定義など）を共有して、定義の二重管理をなくす

ただし、流用するコードが `UnityEngine` に依存していないことが前提です。
このあたりのロジックの切り出し方は以前に書いた記事も参考にしてみてください。

https://zenn.dev/matsuataru/articles/pure_csharp_logic

また、Unity 側と .NET 側では使える C# のバージョンや API が異なるので、`#if UNITY_EDITOR` などのシンボルや、片方にしか存在しない API を使っていないかには注意が必要です。

### Unity を動かすより軽量

同じロジックを Unity Editor 上のメニューや batchmode で動かすこともできますが、

- Unity Editor の起動を待つ
- コンパイルとドメインリロードを待つ
- batchmode の起動を待つ

と、ちょっとデータを調べたいだけなのに待ち時間が積み重なります。

.NET の CLI として切り出しておけば、Unity を立ち上げることなく、`dotnet run` だけでロジックを動かせます。
Unity Editor という重たいプロセスを介さずに済むのが一番のメリットで、手元で確認するときはもちろん、コーディングエージェントに何度も叩かせるときにも、待ち時間が少なくて済みます。

## 型とコンパイラによるチェック

動的型付けの言語だと、コーディングエージェントが書いたコードは「実行してみるまで壊れているかわからない」ことが多いです。
特にチラ裏スクリプトは普段あまり通らない分岐でいきなり落ちる、ということが起きがちです。

C# であれば、`dotnet build` が通った時点で、少なくとも型の不整合やタイポは潰れています。
コンパイルエラーのメッセージは、コーディングエージェントにとってとても良いフィードバックになるので、

> 書く → ビルド → エラーを読む → 直す

のループが速く、確実に回ります。

さらに、

- nullable 参照型
- `TreatWarningsAsErrors`
- Roslyn Analyzer

などを有効にしておくと、チェックの範囲を広げられます。
特に `TreatWarningsAsErrors` を有効にすれば、警告が残っている限りビルドが通りません。
あわせて CLAUDE.md や AGENTS.md に「ビルドが通るまで修正すること」と書いておけば、コーディングエージェントは警告もエラーとして直しにいきます。

体感ですが、コーディングエージェントに任せた後に人間が手直しする量は、動的型付けの言語で書かせたときよりも明らかに減りました。

## Cysharp 系ライブラリでの CLI の書き方

詳しくは 2023 年の記事で紹介しているので、ここでは軽く触れる程度にします。

- **ConsoleAppFramework**
  - メソッドやラムダに引数を書くだけで、引数のパースやサブコマンドを定義できる CLI フレームワーク
  - Source Generator ベースなので、起動が速いです
- **ProcessX**
  - `await "git log --oneline"` のように、外部コマンドをシェル感覚で叩けるライブラリ
  - git / gh / Unity CLI などとの連携がとても楽になります

ConsoleAppFramework でサブコマンドを定義すると、次のようになります。

```csharp:app.cs
#:package ConsoleAppFramework@5.7.13
#:property PublishAot=false

using ConsoleAppFramework;

var app = ConsoleApp.Create();
app.Add("hello", (string name) => Console.WriteLine($"Hello, {name}!"));
app.Add("sum", (int x, int y) => Console.WriteLine(x + y));
app.Run(args);
```

```sh
$ dotnet run app.cs -- hello --name mattun
Hello, mattun!
$ dotnet run app.cs -- sum --x 1 --y 2
3
```

（先頭の `#:` から始まる行については、後ほど file-based app の章で説明します）

### スクリプトが育ってきたときの拡張

チラ裏スクリプトは、使われ始めると機能がどんどん増えていきます。
ConsoleAppFramework であれば、そうなっても書き味を変えずに拡張していけます。

- サブコマンド: `app.Add<T>()` で、クラス単位にコマンドをまとめられる
- DI: `Microsoft.Extensions.DependencyInjection` と組み合わせて、HTTP クライアントや設定をコマンドに注入できる
- Source Generator: 自前の Source Generator と組み合わせて、定義ファイルなどからコマンドを自動生成する、といった拡張もできる

1 ファイルで始めて、必要になったら足していけばよい、というのが気楽で良いところです。

# .NET 10 の file-based app

ここからが本題です。

2023 年の記事ではこんな心の声を書きました。

誰かの心の声 : 「C# で CLI ツール？でもめんどくさいんでしょ？
Hello World 実行するだけでもこれぐらいかかるし...」

当時はトップレベルステートメントで多少マシになったものの、それでも `dotnet new console` で csproj を作って...という手順が必要でした。

.NET 10 で file-based app が導入されたおかげで、このあたりがだいぶ楽になりました。

## 概要

.NET 10 からは csproj なしで .cs ファイル 1 つをそのまま実行できます。

```csharp:hello.cs
Console.WriteLine("Hello, World!");
```

```sh
$ dotnet run hello.cs
Hello, World!
```

これだけです。Python や Ruby のスクリプトと同じ感覚ですね。

## ディレクティブ

csproj に書いていた設定はファイルの先頭に `#:` から始まるディレクティブとして書きます。

```csharp
#:package ConsoleAppFramework@5.7.13
#:property PublishAot=false
#:sdk Microsoft.NET.Sdk
#:project ../Shared/Shared.csproj
```

上から順に、NuGet パッケージの参照、MSBuild プロパティ、SDK の指定（省略時は `Microsoft.NET.Sdk`）、他のプロジェクトの参照です。
ディレクティブの行末に `//` でコメントを書くと、コメントまで値として読まれてビルドエラーになるので注意してください。

NuGet パッケージも `#:package` の 1 行で済むので、Python の venv / pip や JS の node_modules のように「どの環境に何が入っているか」で迷うことがほぼありません。
パッケージは NuGet のキャッシュに入り、使っているバージョンもファイルを見ればわかります。

`#:project` で csproj を参照できるので、先ほどの「Unity 側のコードを Link した csproj」を用意しておけば、file-based app からも Unity 側のロジックを呼び出せます。

## shebang で実行する

macOS や Linux では、先頭に shebang を書いて実行権限を付ければ、シェルスクリプトと同じように直接実行できます。

```csharp:hello.cs
#!/usr/bin/env dotnet
Console.WriteLine("Hello, World!");
```

```sh
$ chmod +x hello.cs
$ ./hello.cs
Hello, World!
```

:::details サンプル: git のコミット数を作者ごとに集計する

ConsoleAppFramework と ProcessX を組み合わせて、指定した期間のコミット数を作者ごとに集計するスクリプトを書いてみます。

```csharp:commit-ranking.cs
#!/usr/bin/env dotnet
#:package ConsoleAppFramework@5.7.13
#:package ProcessX@1.5.6
#:property PublishAot=false

using ConsoleAppFramework;
using Zx;

Env.verbose = false;

await ConsoleApp.RunAsync(args, async (string since = "1.month.ago", int top = 5) =>
{
    // 作者名だけを1行ずつ出力させる
    var log = await $"git log --since={since} --pretty=format:%an";

    var ranking = log
        .Split('\n', StringSplitOptions.RemoveEmptyEntries)
        .GroupBy(author => author)
        .Select(g => (Author: g.Key, Count: g.Count()))
        .OrderByDescending(x => x.Count)
        .Take(top);

    foreach (var (author, count) in ranking)
    {
        Console.WriteLine($"{count,4} {author}");
    }
});
```

```sh
$ ./commit-ranking.cs --since 1.year.ago --top 3
  24 alice
   5 bob
   1 carol
```

:::

## 注意点

実際に使ってみて気になった点をまとめておきます。

- **初回の実行はビルドが走る**
  - 初回は数秒かかりますが、2 回目以降はキャッシュが効きます
  - 私の環境（macOS / .NET SDK 10.0.401）では、上のサンプルが初回で約 3.6 秒、2 回目以降は約 0.2 秒でした
- **PublishAot がデフォルトで有効**
  - file-based app では `PublishAot` がデフォルトで `true` になっています（`dotnet publish` で Native AOT のバイナリを作る設定です）
  - リフレクションを使うライブラリなどで警告やエラーが出る場合は、`#:property PublishAot=false` を指定します
- **shebang 実行だと `--help` が `dotnet run` に食われる**
  - `./commit-ranking.cs --help` とすると、スクリプトのヘルプではなく `dotnet run` のヘルプが表示されてしまいました
  - スクリプト側のヘルプを見たい場合は、`dotnet run commit-ranking.cs -- --help` のように `--` で区切ります
- **カレントディレクトリに csproj があると、そちらが実行される**
  - csproj があるディレクトリで `dotnet run hello.cs` とすると、hello.cs ではなく csproj のプロジェクトがビルド・実行されます
  - Unity プロジェクトの直下には `.csproj` が自動生成されるので、`dotnet run --file hello.cs` のように `--file` を付けて実行します
- **Unity プロジェクトの中に置くときは `Assets/` の外に置く**
  - `Assets/` 配下に置くと、Unity にコンパイル対象として拾われてしまいます
  - リポジトリ直下に `Tools/` などのディレクトリを作って置くのがおすすめです

# コーディングエージェントのハーネスとしての .NET CLI

## コーディングエージェント用の CLI

コーディングエージェントに調査を任せるとき、生のログや巨大なバイナリ、DB をそのまま読ませると、

- コンテキストがすぐに溢れる
- 毎回その場でパース用のスクリプトを書き始める
- その場で書いたスクリプトなので結果が安定しない

といったことが起きがちです。

そこで、データを加工・要約する CLI を C# で用意しておき、コーディングエージェントにはそれを叩かせるようにしています。
検証済みの CLI を使わせることで、結果が安定し、トークンも節約できます。

例えば、次のようなものです。

- アセットやマスタデータの中身を調査する CLI
- 開発サーバーにデバッグコマンドを送る CLI
- ローカル開発環境を診断する CLI

使い方は Skill や CLAUDE.md / AGENTS.md に書いておくのが基本ですが、CLI 自体の `--help` を充実させておけば、コーディングエージェントが自分で使い方を調べてくれます（`--help` の作り方は後ほど紹介します）。

また、標準出力にはデータだけを出し、ログは標準エラーに出す、といったルールを決めておくと、コーディングエージェントが出力をそのまま扱いやすくなります。

「CLI の出力 ＝ コーディングエージェントの入力」になるので、出力フォーマットの設計が重要になってきます。

## ToonEncoder によるトークンの節約

### TOON とは

TOON（Token-Oriented Object Notation）は、LLM に渡すことを前提に設計されたデータフォーマットです。
同じ形のオブジェクトが並ぶ配列なら、キー名をヘッダに 1 回だけ書いて残りを表形式で表現するので、JSON よりもトークン数を減らせます。

```json
[
  {
    "id": 1,
    "name": "sword"
  },
  {
    "id": 2,
    "name": "shield"
  }
]
```

これを TOON にすると、次のようになります。

```
[2]{id,name}:
  1,sword
  2,shield
```

### ToonEncoder

Cysharp 製の ToonEncoder を使うと、System.Text.Json と同じ感覚で TOON を出力できます。
既存の `JsonSerializerOptions` をそのまま使い回せるのが嬉しいところです。

```csharp
var json = JsonSerializer.Serialize(assets, options);
var toon = ToonEncoder.Encode(assets, options);
```

https://github.com/Cysharp/ToonEncoder

人間や他のツール向けには JSON、コーディングエージェント向けには TOON、と出し分けられるようにしておくと便利です。

:::details サンプル: `--format` で JSON と TOON を出し分ける

```csharp:asset-list.cs
#:package ConsoleAppFramework@5.7.13
#:package ToonEncoder@2.0.0
#:property PublishAot=false

using System.Text.Json;
using ConsoleAppFramework;
using Cysharp.AI;

var app = ConsoleApp.Create();
app.Add<AssetCommands>();
app.Run(args);

public class AssetCommands
{
    static readonly JsonSerializerOptions Options = new()
    {
        PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
        WriteIndented = true,
    };

    /// <summary>
    /// アセットの一覧を出力します。
    /// </summary>
    /// <param name="format">-f, 出力形式 (json / toon)</param>
    public void List(string format = "json")
    {
        var assets = new[]
        {
            new AssetInfo("chara_001", "Prefab", 102400),
            new AssetInfo("chara_002", "Prefab", 98304),
            new AssetInfo("bg_title", "Texture2D", 2097152),
        };

        var output = format == "toon"
            ? ToonEncoder.Encode(assets, Options)
            : JsonSerializer.Serialize(assets, Options);
        Console.WriteLine(output);
    }
}

public record AssetInfo(string Name, string Type, long Size);
```

同じデータを出力してみると、次のようになります。

```sh
$ dotnet run asset-list.cs -- list --format json
```

```json
[
  {
    "name": "chara_001",
    "type": "Prefab",
    "size": 102400
  },
  {
    "name": "chara_002",
    "type": "Prefab",
    "size": 98304
  },
  {
    "name": "bg_title",
    "type": "Texture2D",
    "size": 2097152
  }
]
```

```sh
$ dotnet run asset-list.cs -- list --format toon
```

```
[3]{name,type,size}:
  chara_001,Prefab,102400
  chara_002,Prefab,98304
  bg_title,Texture2D,2097152
```

:::

## コーディングエージェントによる CLI の改修

C# で書いておくと、コーディングエージェント自身が「CLI を改修 → ビルド → 実行して確認」のループを 1 セッションで回しやすいです。
改修したあとも C# で書かれているので、他のメンバーがそのまま手を入れられます。

ドキュメントについては README を書かせるよりも、コマンドのメソッドに XML ドキュメントコメントを書かせるのがおすすめです。
先ほどの `asset-list.cs` のように `<summary>` や `<param>` を書いておくと、ConsoleAppFramework がそのまま `--help` の説明として使ってくれます。

```sh
$ dotnet run asset-list.cs -- list --help
Usage: list [options...] [-h|--help] [--version]

アセットの一覧を出力します。

Options:
  -f, --format <string>    出力形式 (json / toon) [Default: @"json"]
```

コードとドキュメントが同じ場所にあるのでずれにくく、コーディングエージェントも `--help` を叩くだけで使い方がわかります。

運用面では、コーディングエージェントに任せていると似たような CLI が乱立しやすいので、ディレクトリ構成や命名のルールはあらかじめ決めておくと良いと思います。

# C#/.NET が向いていないケース

ここまで C# 推しで書いてきましたが、何でもかんでも C# で書けば良いとは思っていません。

- **数行で済む処理**
  - Shell のワンライナーで十分です
- **機械学習・音声認識・データ分析など**
  - ライブラリのエコシステム的に、Python の方が素直です
- **DCC ツール（Houdini、Maya など）の内部スクリプト**
  - そのツールが採用している言語に従うのが一番です
- **起動の速さが最重要な場面**
  - キャッシュが効いていても私の環境で約 0.2 秒かかるので、git hooks のように毎回呼ばれるものでは気になるかもしれません

「全部 C# で書け」ではなく、「迷ったら C#」くらいのスタンスがちょうど良いと考えています。

# 最後に

本記事では、Unity エンジニアがチラ裏スクリプトを C#/.NET で書く意義について紹介しました。

- 書き始めやすさ: .NET 10 の file-based app で、csproj なしに 1 ファイルで書き始められる
- 可読性・保守性: チーム全員が読めて直せる言語で書ける
- 安全性: コーディングエージェントが書いたコードを、型とコンパイラでチェックできる
- 資産の再利用: Unity 側のロジックをそのまま流用でき、Unity を起動するより軽量に動かせる

さらに、ToonEncoder を使えば、コーディングエージェントに渡すハーネスとしてもトークン効率の良い CLI を作れます。

コーディングエージェントの時代は「誰が書いたか」よりも「チームの誰でも読めて直せるか」が大事になってきていると感じます。
.NET 10 の file-based app によって、Unity エンジニアがチラ裏スクリプトを C# で書くハードルはほぼなくなりました。
ぜひ、次のチラ裏スクリプトは C# で書いてみてください。

以上で、QualiArts アドベントカレンダー 2026 の 15 日目の記事を締めたいと思います。

ここまで読んでいただき、ありがとうございました！
