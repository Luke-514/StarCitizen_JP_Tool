# これは何をするためのもの？
Star Citizenを日本語化するための設定を自動で行うツールです。  
[支援版](https://luke514.booth.pm/items/7695181)では設定のバックアップや、蓄積しがちなファイルの削除、ツールの挙動変更などを行うことができます。 
  
<img src="image/tool.jpg" width="50%" />  
  
# 主な機能
・Star Citizenの日本語化、日本語化解除  
&emsp;(最新の[日本語化ファイル](https://github.com/stdblue/StarCitizenJapaneseResources)を自動で取得します)  
・カスタム翻訳の適用(3.2.0以降)  
・日本語化ファイル、ツールの更新確認  
・作者独自の推奨スペック確認  
・RSI Launcherを起動する  
  
# 支援版限定の機能
・設定や各種プロファイル・プリセットのバックアップ、復元、コピー  
・設定(userフォルダ)、蓄積されたゲームログ、シェーダーフォルダの削除  
・ゲームフォルダ名の変更  
・ツール上でのuser.cfgの編集  
・ScreenShotフォルダを開く  
・Star Citizenのログなどを一括取得  
・更新確認機能のON/OFF  
・ツールの最前面表示ON/OFF  
・ウィンドウサイズの自動調整ON/OFF  
・ウィンドウサイズ指定(自動調整OFF時のみ)  
・テキストサイズ変更  
・テキストと背景の色変更(カラーコードでも指定可)  
・日本語化ファイル取得先変更  
&emsp;(GitHubのReleasesで配布されている物のみ)  
・コマンドラインから日本語化ファイルの一括更新(3.3.0以降)  
  
# ツールのダウンロードと起動
1.&nbsp;[**Releases**](https://github.com/Luke-514/StarCitizen_JP_Tool/releases/latest)からツールのZipファイル(StarCitizen_JP_Tool.zip)をクリックしてダウンロードします  
  
&emsp;<a href="https://github.com/Luke-514/StarCitizen_JP_Tool/releases/latest"><img src="image/download.png" width="200" alt="ダウンロードはこちら！"></a>  
  
2.&nbsp;任意の場所でZipファイルを展開し、StarCitizen_JP_Tool.exeを起動してください  
&emsp;<img src="image/start.png" width="70%" />  
  
# 利用上の注意(共通)
> [!CAUTION]  
>・一度もStar Citizenを起動したことが無い場合は、ツールの利用前にStar Citizenを起動してください  
>&emsp;(インストール先が見つからない場合は、推奨スペックチェックのみ利用可能な制限モードで起動します)  
>  
> &emsp;Star Citizenのアカウント登録、購入、インストールの方法は以下の記事をご覧ください  
> &emsp;https://lukesplaygrounds.com/how-to-start-star-citizen/  
>  
>・ツールを利用される際はStar Citizenを落としてからご利用ください  
>&emsp;(Star Citizenを起動したままだと設定などが反映されません)  
>  
>・自動で生成されるToolDataフォルダは削除しないでください  
>&emsp;(削除するとツールが正しく動作しなくなる可能性があります)  
>  
>・日本語化ファイルは翻訳途中のため、英語/機械翻訳/手動翻訳が混ざっています  
>&emsp;ローカライゼーション自体にバグが点在しています  
  
# 推奨スペックチェックツール利用上の注意
> [!CAUTION]  
>・あくまでも作者が考えた推奨スペックに適合するかのチェックツールです  
>&emsp;一部がNGでも、遊ぶことのできるPCは沢山ありますので、参考程度にご利用ください  
>
>・一部の特殊な製品は結果がNGとして表示されることがあります  
>
>・VRAMが取得できない製品は結果がN/Aとして表示されることがあります
> 
>・判定基準などは以下の記事をご覧ください  
>&emsp;https://lukesplaygrounds.com/recommended-pc-specs-for-star-citizen/  
  
# バックアップツール利用上の注意(支援版限定)
> [!CAUTION]
>・バックアップできるのは設定、キャラクタープロファイル、操作プロファイル、電力プリセットです  
>  
>・バージョンによってはキーバインドや各種設定の内容が大幅に変わり、  
>&emsp;復元しても正しく動作しない可能性があります  
>  
>・キャラクタープロファイルをバックアップ・復元する場合は、  
>&emsp;手動でキャラクターカスタマイズ画面からImport/Exportする必要があります  
>&emsp;<img src="image/char menu.jpg" width="60%" />  
>&emsp;<img src="image/char save.png" width="60%" />  
>  
>・操作プロファイルをバックアップ・復元する場合は、手動でゲーム内からImport/Exportする必要があります  
>&emsp;詳しい手順は[公式ナレッジ](https://support.robertsspaceindustries.com/hc/en-us/articles/360000183328-Create-export-and-import-custom-profiles)を参考にしてください
>  
>・バックアップできる電力プリセットは、エンジニアリング端末から手動で作成したものが対象です  
>  
>・コピー機能はバックアップされた設定などを別のバージョンのバックアップフォルダへコピーする機能です  
> &emsp;(コピー後はコピー先のバージョンで復元を実施しないと設定が反映されません)  
>  
>・バックアップしたファイルなどは、ツールのあるフォルダに生成されるBackupDataフォルダ内にあります  
  
# 設定・ファイル削除ツール利用上の注意(支援版限定)
> [!CAUTION]
> ・削除対象に表示されたフォルダは中身ごと完全削除しますので、  
> &emsp;表示された対象をよく確認してから削除を実施してください  
>  
> ・操作設定等は消去されますので、必要な方はバックアップツールでバックアップしてください  
  
# ゲームフォルダ名変更ツール利用上の注意(支援版限定)
> [!CAUTION]  
>・複数のバージョンがインストールされていると正しく動作しません  
>&emsp;インストールされているバージョンが１つのときのみお使いください
>
>・ランチャーのゲームバージョンは手動で変更する必要があります
  
# user.cfg編集ツール利用上の注意(支援版限定)
> [!CAUTION]  
>・１行あたり１つのコマンドのみを記載してください  
>
>・Star Citizenを起動している場合は、再起動した後に記載した設定が反映されます
> 
>・利用可能なコマンド一覧は以下の英語Wikiをご覧ください  
>&emsp;https://starcitizen.tools/Console_commands
  
# 右側にあるツール類利用上の注意(支援版限定)
> [!CAUTION]  
>・ScreenShotを開くツールは選択しているバージョンのScreenShotフォルダを開きます
>
>・ログ取得ツールは選択しているバージョンのログを取得します  
> &emsp;(Game.log、log.log、user.cfg、global.iniを取得します)
>
>・ログ取得ツールはStar Citizenを終了させてから利用してください
  
# 日本語化ツールの使い方
1.&nbsp;「日本語化」を押します  
&nbsp;&emsp;(ツール起動時は日本語化ツールが選択されています)  
&nbsp;&emsp;<img src="image/jp.jpg" width="50%" />  
  
2.&nbsp;日本語化したいバージョンを選択し、「進む」を押してください  
&nbsp;&emsp;(通常はLIVEでOKです)  
  
3.&nbsp;確認画面が出ますので、問題なければ「はい」を押してください  
&nbsp;&emsp;(「いいえ」を押すと、前の画面に戻ります)  
  
4.&nbsp;「日本語化が完了しました。」と出力されていれば、日本語化が完了しているはずですので、  
&nbsp;&emsp;ゲームを起動してみてください  
  
# 推奨スペックチェックツールの使い方
1.&nbsp;「スペック確認」を押します  
&nbsp;&emsp;<img src="image/spec.jpg" width="50%" />  
  
2.&nbsp;推奨スペック確認を実行してもよければ、「はい」を押してください  
  
# バックアップツールの使い方(支援版限定)
1.&nbsp;「バックアップ」を押します  
&emsp;<img src="image/br.jpg" width="50%" />  
  
2.&nbsp;バックアップ・復元・コピーのうち、実施したいモードを選択して「進む」を押してください  
  
3.&nbsp;選択したモードを実施したいバージョンを選択して、「進む」を押してください  
&nbsp;&emsp;(コピーを実施する場合はコピー元とコピー先のバージョンを選択してください)  
  
4.&nbsp;対象のファイル等が表示されるので、問題なければ「はい」を押してください  
  
※設定を別のバージョンにコピーしたい場合はバックアップ → コピー → 復元の順番で実施してください  
&emsp;例：LIVEをバックアップ → LIVEからPTUにコピー → PTUを復元  
  
# 設定・ファイル削除ツールの使い方(支援版限定)
1.&nbsp;「設定・ファイル削除」を押します  
&nbsp;&emsp;<img src="image/us.jpg" width="50%" />  
  
2.&nbsp;設定、バックアップされたログ、シェーダーフォルダを消したいバージョンを選択して「進む」を押してください  
  
3.&nbsp;削除対象が表示されるので、消したくないもののチェックを外し、問題なければ「はい」を押してください  
&nbsp;&emsp;(userは設定フォルダ、sc-alpha～はシェーダーフォルダです)  
  
# ゲームフォルダ名変更ツールの使い方(支援版限定)
1.&nbsp;「フォルダ名変更」を押します  
&nbsp;&emsp;<img src="image/cfn.jpg" width="50%" />  
  
2.&nbsp;変更前と変更後のバージョンを選択して、「進む」を押してください  
  
3.&nbsp;確認画面が出ますので、問題なければ「はい」を押してください  
  
4.&nbsp;Star Citizenのランチャーを起動し、変更後のバージョンで起動してください  
  
# user.cfg編集ツールの使い方(支援版限定)
1.&nbsp;「user.cfg編集」を押します  
&nbsp;&emsp;<img src="image/cfg.jpg" width="50%" />  
  
2.&nbsp;user.cfgを編集したいバージョンを選択し、「進む」を押してください  
  
3.&nbsp;編集画面が出ますので、必要な設定を記載するか、  
&nbsp;&emsp;プルダウンで追加する設定を選択し、「追加」を押してください  
&nbsp;&emsp;<img src="image/cfge.jpg" width="50%" />  
  
4.&nbsp;編集が完了したら、「保存」を押すか、Ctrl + Sで保存してください  
&nbsp;&emsp;(Star Citizenが起動している場合は、再起動後に設定が有効になります)  
  
# ショートカット
進む・適用　　　：Enter  
戻る　　　　　　：Esc  
保存(支援版のみ) ：Ctrl + s  
ツールを終了する：Ctrl + w  
  
# よくある質問
Q.&nbsp;ツールが起動しない  
A.&nbsp;Zipファイルを展開してからご利用ください  
&emsp;<img src="image/unzip.jpg" width="70%" />  
  
Q.&nbsp;ツールを起動するとWindows Defenderに止められる  
A.&nbsp;詳細情報を押すと出てくる実行ボタンを押してください  
&emsp;<img src="image/defender.jpg" width="45%" />
<img src="image/defender_accept.png" width="45%" />  
  
Q.&nbsp;ツールを起動するとスマート アプリ コントロールに止められる  
A.&nbsp;Windows セキュリティ → アプリとブラウザー コントロール → スマート アプリ コントロールの設定から  
&nbsp;&emsp;スマート アプリ コントロールをオフにして起動してください  
&emsp;<img src="image/sac.jpg" width="90%" />  
  
Q.&nbsp;Replace.txtを利用して、一部の翻訳を独自の翻訳に置き換えたい場合はどうすればいいですか？  
A.&nbsp;日本語化ツールがあるフォルダに置き換えたいキーと翻訳を記載したReplace.txtを配置して日本語化すると、  
&nbsp;&emsp;日本語化ファイル(global.ini)の対応する翻訳を置き換えます(3.2.0以降)  
&emsp;<img src="image/replace.jpg" width="20%" />  
  
&nbsp;&emsp;※自前のReplace.txtを利用される場合は、BOM付きUTF-8で保存してください  
&nbsp;&emsp;※Replace.txtに日本語化ファイルに無いキーを記載しても反映されません  
&nbsp;&emsp;※Replace.txtに重複したキーがあると置き換えに失敗します  
  
Q.&nbsp;自分で配置したuser.cfgがある場合はどうなりますか？  
A.&nbsp;user.cfgが配置されている場合は日本語化に必要な情報を追記します  
&nbsp;&emsp;(既に必要な情報が記載されていれば何もしません)  
  
Q.&nbsp;アップデート後にStar Citizenを起動したら、文字化けのような表示が出た  
A.&nbsp;ツールを起動し、「最新の日本語化ファイルがリリースされています」と出ている場合は、  
&nbsp;&emsp;日本語化ファイルが更新されていますので、再度日本語化を実施してください  
&nbsp;&emsp;<img src="image/update.jpg" width="50%" />  
  
Q.&nbsp;日本語化を解除したい  
A.&nbsp;左上の日本語化解除ボタンを押して、日本語化解除モードへ切り替えてください  
&nbsp;&emsp;(その後の操作方法は日本語化の時とほぼ同じです)  
&nbsp;&emsp;<img src="image/djp.jpg" width="50%" />  
  
Q.&nbsp;任意の日本語化ファイルを導入したい(検証用バージョン等)  
A.&nbsp;右上のファイルボタンを押して、global.iniを選択した後に日本語化を実施してください  
&nbsp;&emsp;(ツールのあるフォルダにglobal.iniを配置して日本語化を実施してもよいです)  
&nbsp;&emsp;<img src="image/se.jpg" width="50%" />  
  
Q.&nbsp;LIVE以外の日本語化ファイルが最新かどうか確認したい  
A.&nbsp;日本語化モードの状態で確認したいバージョンを選択すると、最新の日本語化ファイルかどうかが表示されます  
  
Q.&nbsp;Star Citizenがクラッシュした後に、ツールを利用しようとしたら起動しなくなった  
A.&nbsp;Star Citizenをもう一度起動しなおし、正常に終了させてから、ツールを起動してみてください  
  
Q.&nbsp;ツールをしばらく使っていたら、ツールの動作がおかしくなった or 更新を検知しなくなった  
A.&nbsp;GitHubのAPI制限に引っかかったことが原因と考えられますので、１時間後に再度お試しください  
  
Q.&nbsp;上記いずれでも解決しない問題がある  
A.&nbsp;アンチウイルスソフトの例外リスト等への登録と、管理者権限での起動を試してみてください  
  
Q.&nbsp;以前提供されていたv1.x.xとv2.x.x、v3.x.xの旧バージョンのサポート状況は？  
A.&nbsp;サポートは終了しましたが、利用規約は最新のものが適用されます  
&nbsp;&emsp;誤作動などが発生してもサポートできませんので、最新版をご利用ください  
  
Q.&nbsp;コマンドラインから日本語化ファイルの更新を一括で実施したい  
A.&nbsp;支援版のみ、コマンドラインから`ツールの配置パス\StarCitizen_JP_Tool.exe update`と実行することで、  
&nbsp;&emsp;インストールされている全てのバージョンに対して日本語化ファイルの更新を試みます(3.3.0以降)  
  
&nbsp;&emsp;※上級者向け機能です  
&nbsp;&emsp;※必ず一度は通常通りツールを起動していただく必要があります  
  
Q.&nbsp;バグを見つけた！  
A.&nbsp;[お問い合わせ](https://lukesplaygrounds.com/about/)から使用しているツールのバージョンと発生している症状、  
&nbsp;&emsp;Star Citizenのインストール有無をご連絡いただけますと幸いです  
  
# 利用規約
許可  
・個人利用  
・SNSや動画、ブログでの紹介  
&emsp;(掲載連絡は不要ですが、当ページのリンク(直ダウンロードリンクは禁止)を貼ってください)  
  
禁止  
・商用利用  
・二次配布  
・譲渡  
・改造  
・リバースエンジニアリング  
・逆コンパイル  
・コードの転用  
  
特記  
・SNSなどで紹介コードスパム、アカウント登録リンクスパム、配信スパム、コミュニティ募集スパムなどを  
　頻繁に繰り返している方と、それらの拡散・支援を行った方の本ツールの利用を禁止します  
  
・作者や日本語化プロジェクトに対する誹謗中傷・誤情報を流した方と、CIGに対して過剰な誹謗中傷を行っている方、  
　それらの拡散・支援を行った方の本ツールの利用を禁止します  
  
・本ツールの配布はLuke-514のGitHub、Luke’s Playgrounds、Luke514’s Shop以外では一切許可しておりません  
  
・Replace.txtのみ、収益化せず、あらゆる宣伝を含まない場合は配布可能です(3.2.0以降)  
　(元になったデータがある場合はライセンスを必ず順守してください)  
  
・Replace.txtを配布する場合は、[X](https://x.com/rx_luke)、[お問い合わせ](https://lukesplaygrounds.com/about/)、DiscordのDM、  
　[Star Citizen Japan Community](http://discord.gg/Wa99tKE48e)のオフトピックチャンネルのいずれかでLuke宛にご連絡ください  
  
・Star Citizen Japan Community(SCJP)版日本語化ファイルの翻訳を含んだReplace.txtを配布する場合は、  
　[Star Citizen Japan Community](http://discord.gg/Wa99tKE48e)の日本語化作業所チャンネルへご連絡いただき、[日本語化ファイル配布元](https://github.com/stdblue/StarCitizenJapaneseResources)のリンク、  
　Star Citizen Japan Community Localization Teamの帰属表示を必ず含めてください  
  
・利用規約に違反された場合は利用料、賠償金をお支払いいただきます  
  
※本規約は予告なく変更されることがあります  
  
# 免責事項
本ツールは現状のまま提供されます。作者は本ツールの機能、性能、正確性について一切の保証を行いません。  
本ツールは予告なく仕様変更、配布中止、更新停止を行うことがあります。  
This tool is provided "as is." The author makes no warranties whatsoever regarding the functionality, performance, or accuracy of this tool.  
This tool may be subject to specification changes, discontinuation of distribution, or cessation of updates without prior notice.  
  
作者は、付随的損害、間接損害、特別損害、将来の損害、逸失利益にかかる損害、およびデータの消失について、賠償の責任を負わないものとします。  
利用者に損害が生じた場合、作者に故意または重過失がある場合を除き、利用者に現実に生じた直接かつ通常の損害に限り、賠償責任を負うものとします。  
The author shall not be liable for incidental damages, indirect damages, special damages, future damages, lost profits, or loss of data.  
In the event of damage to the user, the author shall only be liable for direct and ordinary damages actually incurred by the user,  
except in cases of willful misconduct or gross negligence on the part of the author.  
  
Star Citizen®、Roberts Space Industries®、Cloud Imperium®はCloud Imperium Rights LLCの登録商標です。  
Star Citizen®, Roberts Space Industries® and Cloud Imperium ® are registered trademarks of Cloud Imperium Rights LLC  
  
本サイトは非公式のStar Citizenファンサイトです。Cloud Imperiumグループ企業とは一切関係ありません。  
当サイトのホストまたはユーザーによって作成されていないすべてのコンテンツは、それぞれの所有者に帰属します。  
This is an unofficial Star Citizen fan site, not affiliated with the Cloud Imperium group of companies.  
All content on this site not authored by its host or users are property of their respective owners.  
  
<img src="image/MadeByTheCommunity_Black.png" width="15%" />  
  
# 日本語化ファイル(global.ini)ライセンス
https://github.com/stdblue/StarCitizenJapaneseResources/blob/master/LICENSE  
© 2023 Star Citizen Japan Community Localization Team  
  
# 作者
Luke514  
X：@rx_luke  
  
[お問い合わせ](https://lukesplaygrounds.com/about/)
  
# Special Thanks
blackhaimu  
SEAGANG  
Ugachain  
aritu  
NTKestrel  
Shinnryuu  
MoMoShrine  
クレクレ柴犬  
Popolilo  
あしま  
yoidore_music  
calico_mochi  
muraosa0404  
KOTARO  
ぽえな  
NAREL  
たんぽぽ  
Kalani  
匿名で支援いただいた皆様  
検証版をテストいただいた皆様  
Star Citizen Japan Community Localization Team  
[Star Citizen Japan Community](http://discord.gg/Wa99tKE48e)  
  
# 寄付
<a href="https://www.buymeacoffee.com/Luke514" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
