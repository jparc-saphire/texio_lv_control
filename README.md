# texio_lv_control
texioの直流安定化電源（以下LV）のセットアップまわり

## how to set IP address
LV単体で設定できる

### 手順

1. functionモードからIPアドレスほかネットワークの設定ができる

## hot to call LV control command
ポートにTCPで文字を送るとコマンドとして解釈される  \
ポート番号は2268で固定

### コマンド書式
"#<デバイス番号> <コマンド> ... \n"　の文字列を送る\
例 "VOLT? \n"

## how to use python script
スクリプト自体はwip

### 構成
IPアドレスの対応ほかは \
"texio_network_config.yaml"に分離　\

実際のコマンド呼び出しはyamlを読んだpythonスクリプトが実行

出力はcliにそのまま