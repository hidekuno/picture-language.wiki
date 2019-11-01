- 準備
```
(draw-init)
```
- SICP関連プログラムのロード方法
```
(load-file "${install-dir}/picture-language/sicp/abstract-data.scm")
(load-file "${install-dir}/picture-language/sicp/painter.scm")
(load-file "${install-dir}/picture-language/sicp/segments.scm")
(load-file "${install-dir}/picture-language/sicp/fractal.scm")
(load-file "${install-dir}/picture-language/sicp/demo.scm")
```
- フラクタル図形デモプログラムのロード方法
```
(load-file "${install-dir}/picture-language/fractal/tree.scm")
(load-file "${install-dir}/picture-language/fractal/dragon.scm")
(load-file "${install-dir}/picture-language/fractal/hilbert.scm")
(load-file "${install-dir}/picture-language/fractal/koch.scm")
(load-file "${install-dir}/picture-language/fractal/sierpinski.scm")
```

- SICP図形言語でイメージデータが動作しない(描画エンジンがcairoではないため)
    - ${install-dir}/picture-language/sicp/roger.scm
    - ${install-dir}/picture-language/sicp/demo.scm の一部
