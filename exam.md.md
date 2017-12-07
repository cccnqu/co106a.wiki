# 期末考模擬試題

1. 給你下列元件，請設計出 RAM8, 先畫電路圖，然後寫出 HackHDL 程式。

```
CHIP Register {
    IN in[16], load;
    OUT out[16];
}

CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];
}

CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;
}
```

RAM8 的原型定義如下

```
CHIP RAM8 {
    IN in[16], load, address[3];
    OUT out[16];

    PARTS:
    // Put your code here:
}
```