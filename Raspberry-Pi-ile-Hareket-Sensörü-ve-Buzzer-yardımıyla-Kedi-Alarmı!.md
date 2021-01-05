 ### Herkese merhabalar! 

### Bugün sizlere YouTube'a eklediğim Raspberry Pi ile Evcil Hayvan Güvenliği için Kedi Alarmı Yapımı videosunu çalıştırabilmeniz adına gereken kodu paylaşıyorum.
### Umarım evcil hayvanlarınızın güvenliğini sağlama konusunda bu proje sizlere bir nebze de olsa yardımcı olur.

### Projenin yapım aşamaları ve gereken ekipmanlara buradan **ulaşabilirsiniz**: **https://www.youtube.com/watch?v=gGo_gpns0wI&t=137s**

> import RPi.GPIO as GPIO

> import time

> GPIO.setmode(GPIO.BCM)

> GPIO.setup(23, GPIO.IN) #Hareket Sensörü

> GPIO.setup(24, GPIO.OUT) #BUzzer

> try:

> > >time.sleep(2) #Sensörü Dinlendiriyoruz

> > >while True:

> > > > if GPIO.input(23):

> > > > GPIO.output(24, True)

> > > > time.sleep(1) #Buzzer 1 saniyeliğine aktif hale geldi

> > > > GPIO.output(24, False)

> > > > print("Evcil Hayvanınız algılandı...")

> > > > time.sleep(2) #çoklu algılamayı önlemek için

> > >time.sleep(0.5) #döngü gecikmesi, algılama süresinden az olmalıdır.

> except:
> > > GPIO.cleanup()