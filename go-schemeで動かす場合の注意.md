- SICP関連プログラムのロード方法
```
(load-file "${install-dir}/picture-language/sicp/abstract-data.scm")
(load-file "${install-dir}/picture-language/sicp/painter.scm")
(load-file "${install-dir}/picture-language/sicp/wave.scm")
(load-file "${install-dir}/picture-language/sicp/fractal.scm")
```

- SICP関連プログラムをロードした後で、frameを下記のように作成する
```
(define frame (make-frame (make-vect 0 0) (make-vect 718 0) (make-vect 0 558)))
```

- SICP図形言語でイメージデータが動作しない(描画エンジンがcairoではないため)
    - ${install-dir}/picture-language/sicp/roger.scm
    - ${install-dir}/picture-language/sicp/demo.scm
