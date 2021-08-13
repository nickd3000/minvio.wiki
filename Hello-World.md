
The simplest way to get started is to use the MinvioApp class, below is a basic example you can use to get started.


    public class MinvioAppExample extends MinvioApp {
    
        int x = 0;
    
        public static void main(String... args) {
            MinvioApp app = new MinvioAppExample();
            app.start(new BasicDisplayAwt(600, 300), "Minvio App Example", 30);
        }
    
        @Override
        public void draw(BasicDisplay bd, double delta) {
            x++;
            if (x > 200) x = 0;
            bd.cls(new Color(207, 198, 179));
            bd.setDrawColor(new Color(17, 52, 69, 215));
            bd.drawText("Hello, World", x, 100);
        }
    }
