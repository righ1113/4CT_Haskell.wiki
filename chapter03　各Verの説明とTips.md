
<br />
<br />
<br />

# ver0_src
* C言語のソースから愚直にHaskellに移植したもの。  
* 未完成のままver1_srcに移行する。

<br />
<br />
<br />

# ver1_src
* 破壊的代入をやめて`Lens`を使う。  
* かなり強引にrules7HS.txt, unavoidableHS.txtを読み込んでいる。  
* これも未完成のままver2srcに移行する。

<br />
<br />
<br />

# ver2src
* stackで開発する。  
* これも未完成のままver3srcに移行する。

<br />
<br />
<br />

# ver3src
* miniEgisonを導入する。  
（現状`match`式を`if`式の代わりにしか使っていない）
* これも未完成のままver4srcに移行する。  

<br />
<br />
<br />

# ver4src
* モナド変換子を使う。  
* ガードを多用する。  
* Arrowの導入は見送った。  

<br />
<br />
<br />

# Tips
## Lens
`Lens`とは、タプルやリストやレコードに対しgetterやsetterを提供するものである。  
* 参考記事（新しいタブで開いてください）  
<a href="http://myuon-myon.hatenablog.com/entry/20121228/1356708483" target="_blank">Lensで行こう！ - Just $ A sandbox</a>  
<a href="http://fumieval.hatenablog.com/entry/2014/02/01/222350" target="_blank">Lensを使うぜ！ - モナドとわたしとコモナド</a>  

## 大域脱出
C言語は`return`文を使って、どこでも大域脱出できる。  

* ver0_srcでは`MaybeT`で実現していた。  
* ver1_srcではアルゴリズムを工夫して、大域脱出を使わないようにした。  
以下の関数を使用した。  
```haskell
-- 参考記事：https://mkotha.hatenadiary.org/entry/20110430/1304122048
myLoop :: (accT -> a -> (accT -> b) -> b) -> (accT -> b) -> accT -> [a] -> b
myLoop _ g acc []     = g acc
myLoop f g acc (x:xs) = f acc x $ \acc' -> myLoop f g acc' xs
```

* ver2srcで改良した。  
```haskell
foldlCont :: (b -> a -> ContT r m b) -> b -> [a] -> ContT r m b
foldlCont = foldlM
```

* ver4srcでは`MaybeT`を復活させた。  

## `break`と`continue`
Haskellには`break`や`continue`がない。以下を参考にした。  
* 参考記事（新しいタブで開いてください）  
<a href="https://qiita.com/vain0x/items/ddef84e3959dffe6a88d" target="_blank">break可能なループを書こう - 関数型プログラミングのテクニック - Qiita</a>  

<br />
<br />
<br />
