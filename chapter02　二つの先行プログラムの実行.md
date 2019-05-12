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
とあったら、中心の次数が7のグラフは、放電法で  
- 負電荷となって矛盾する  
- 正電荷の場合は、近くに好配置の一つが存在する  

が言えた事になる。  

出力されるoutlet.etは謎。  

4. 「reduce」フォルダ内で以下をコマンドプロンプトで実行する。
> gcc reduce.c  
> a > output.txt  

output.txtを開いて、最後に  
「Reducibility of 633 configurations verified」  
とあったら、633の好配置が、全て可約であることが言えた事になる。  

.  
.  

# 「Coq-proof」の実行方法
1. Coq, SSReflectをインストールする。  
1. https://github.com/math-comp/fourcolor  
から「theories」以下のソースコードを取ってくる。  
1. 各.vファイルの始めのほうにある「From fourcolor」を消す。  
1. 以下の順番でコンパイルする。「coqc」はコンパイルするコマンド。  
> coqc hypermap.v  
> coqc walkup.v  
> coqc grid.v  
> coqc matte.v  
> coqc jordan.v  
> coqc geometry.v  
> coqc color.v  
> coqc dyck.v  
> coqc ctree.v  
> coqc part.v  
> coqc discharge.v  
> coqc initctree.v  
> coqc cfmap.v  
> coqc configurations.v  
> coqc cfcolor.v  
> coqc cfcontract.v  
> coqc chromogram.v  
> coqc coloring.v  
> coqc cube.v  
> coqc approx.v  
> coqc finitize.v  
> coqc quiz.v  
> coqc cfquiz.v  
> coqc gtree.v  
> coqc initgtree.v  
> coqc ctreerestrict.v  
> coqc gtreerestrict.v  
> coqc kempetree.v  
> coqc cfreducible.v  
> coqc job001to106.v job107to164.v job165to189.v job190to206.v job207to214.v  
> coqc task001to214.v  
> coqc job215to218.v job219to222.v job223to226.v job227to230.v job231to234.v  
> coqc task215to234.v  
> coqc job235to238.v job239to253.v job254to270.v job271to278.v job279to282.v  
> coqc task235to282.v  
> coqc job283to286.v job287to290.v job291to294.v job295to298.v job299to302.v  
> coqc task283to302.v  
> coqc job303to306.v job307to310.v job311to314.v job315to318.v job319to322.v  
> coqc task303to322.v  
> coqc job323to383.v job384to398.v job399to438.v job439to465.v job466to485.v  
> coqc task323to485.v  
> coqc job486to489.v job490to494.v job495to498.v job499to502.v job503to506.v  
> coqc task486to506.v  
> coqc job507to510.v job511to516.v job517to530.v job531to534.v job535to541.v  
> coqc task507to541.v  
> coqc job542to545.v job546to549.v job550to553.v job554to562.v job563to588.v  
> coqc task542to588.v  
> coqc job589to610.v job611to617.v job618to622.v job623to633.v  
> coqc task589to633.v  
> coqc quiztree.v  
> coqc hubcap.v  
> coqc redpart.v  
> coqc patch.v  
> coqc kempe.v  
> coqc snip.v  
> coqc gridmap.v  
> coqc discretize.v  
> coqc sew.v  
> coqc revsnip.v  
> coqc birkhoff.v  
> coqc contract.v  
> coqc embed.v  
> coqc present.v  
> coqc present5.v present6.v present7.v present8.v present9.v present10.v present11.v  
> coqc unavoidability.v  
> coqc reducibility.v  
> coqc real.v  
> coqc realplane.v  
> coqc realsyntax.v  
> coqc realprop.v  
> coqc combinatorial4ct.v  

5. fourcolor.vをCoqIdeで開き、[Ctrl]+↓で読み込みを進める。  
以下のように緑になったら、Coqで四色定理が証明された事になる。  
![Coqで4CT証明](img/goal.jpg "Coqで4CT証明")  

.  
.  
