# XamSpreadsheetチャート表示機能

XamSpreadsheet でチャートを表示するサンプルです。
XamSpreadsheet は、バージョン 19.1 からチャートの表示に対応しています。`ChartAdapter` に `SpreadsheetChartAdapter` を設定し、`Workbook` に折れ線グラフ付きのシートを読み込ませます。

詳しい解説は、KB 記事「[XamSpreadsheetチャート表示機能](https://kb.jp.infragistics.com/?p=2286)」を参照してください。

## ポイント

- [MainWindow.xaml](XamSpreadsheet/MainWindow.xaml): `XamSpreadsheet.ChartAdapter` に `SpreadsheetChartAdapter` を指定しています。
- [MainWindow.xaml.cs](XamSpreadsheet/MainWindow.xaml.cs): コードで `Workbook` を作り、セルに数値を入れて、`Shapes.AddChart` で折れ線グラフを追加し、`xamSpreadsheet1.Workbook` に設定しています。

## 実行方法

Visual Studio でソリューション `XamSpreadsheet.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.6 で、Infragistics WPF 19.2 のアセンブリ (`InfragisticsWPF4.*`) を参照しています。Infragistics のアセンブリはリポジトリに含めていないため、Ultimate UI for WPF をインストールするなどして、参照を解決してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
