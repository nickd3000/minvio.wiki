## drawText()

![Image Minvio example CubeWave](https://github.com/nickd3000/minvio/blob/master/docs/wiki/drawText.png)

    bd.drawText("Hello, world", 30, 70);

***

![Image Minvio example CubeWave](https://github.com/nickd3000/minvio/blob/master/docs/wiki/drawText_b.png)

    Font font1 = new Font("Times New Roman", Font.PLAIN, 20);
    Font font2 = new Font("Menlo", Font.PLAIN, 20);

    bd.setFont(font1);
    bd.drawText("Hello, world", 30, 70);
    bd.setFont(font2);
    bd.drawText("Hello, world", 30, 100);

***

![Image Minvio example CubeWave](https://github.com/nickd3000/minvio/blob/master/docs/wiki/drawText_c.png)

    String fonts[] = BasicDisplay.getAvailableFontNames();

    Font font = new Font(fonts[fonts.length / 2], Font.PLAIN, 30);

    bd.setFont(font);
    bd.drawText("Hello, world", 30, 70);

***
## getDistinctColor()

![Image Minvio example CubeWave](https://github.com/nickd3000/minvio/blob/master/docs/wiki/getDistinctColor.png)

    bd.setDrawColor(bd.getDistinctColor(1, 1));
    bd.drawFilledRect(50, 50, 50, 100);

    bd.setDrawColor(bd.getDistinctColor(16, 0.2));
    bd.drawFilledRect(100, 50, 50, 100);

***