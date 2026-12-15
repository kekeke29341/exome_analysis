# エクソーム変異リストの絞り込み

2014 年の Python 2 スクリプトです。タブ区切りの変異表から、既知 SNP（rs 番号）を除いた候補を書き出します。VCF パーサではなく、決まった列番号を直接見ています。保守していません。

## 使い方

```bash
mkdir -p build
python exome_analysis.py AR.txt AD.txt known_genes.txt
```

- 引数 1: AR の表。出力名はファイル名の先頭 10 文字
- 引数 2: AD の表
- 引数 3: カンマ区切りの既知遺伝子
- 出力: `build/candidate_list_<name>`

`check_standard_mutation` は MAF 0.05 未満、rs 番号なし、nonsense を含まない行を残します。列は 11（効果）、23（rs）、41（MAF）です。入力の列がずれると黙って落ちます。

`tmp[10] in known_genes == True` と `tmo[41]` は比較が常に偽になるバグだったので直してあります。
