- SICP関連プログラムをロードした後で、frameを下記のように作成する
```
(define frame (make-frame (make-vect 0 0) (make-vect 718 0) (make-vect 0 558)))
```

- SICP図形言語でイメージデータが動作しない(描画エンジンがcairoではないため)