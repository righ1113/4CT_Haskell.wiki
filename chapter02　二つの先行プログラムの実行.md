# 「RSST」の実行方法

1. MinGWなどでgccを持ってくる。  
2. https://people.math.gatech.edu/~thomas/OLDFTP/four/  
から各ファイルをダウンロードして、以下のように配置する。  
```idris
dischargeフォルダ
  discharge.c
  present7
  rules
  unavoidable.conf
reduceフォルダ
  reduce.c
  unavoidable.conf
```

3. 「discharge」フォルダ内で以下をコマンドプロンプトで実行する。
> gcc discharge.c  
> a present7 0 4 > output07.txt  

output07.txtを開いて、最後に  
「present7 verified.」  
とあったら、次数7のグラフは、放電法で  
- 負電荷となって矛盾する  
- 正電荷の場合は、近くに好配置の一つが存在する  
が言えた事になる。  
出力されるoutlet.etは謎。  

4. 「reduce」フォルダ内で以下をコマンドプロンプトで実行する。
> gcc reduce.c  
> a > output.txt  

output.txtを開いて、最後に  
「Reducibility of 633 configurations verified」  
とあったら、633の好配置が可約であることが言えた事になる。  

.  
.  

# 「Coq-proof」の実行方法
