# CSV形式のデータの読み込み
CSVファイルを読み込み、先頭5行のみ表示する。先頭5行を表示させることで、どのようなデータ列が存在するのか、それぞれのデータ列の関係性などデータの大枠を掴むことができる。
```
import pandas as pd
customer_master = pd.read_csv('customer_master.csv')
print(customer_master.head())
```