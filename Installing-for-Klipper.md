Since the code is still in Beta, it have not been committed to the offical klipper github,so need to change the clone link while install klipper for Bed Distance sensor:

instead the following command line 
```
git clone https://github.com/Klipper3d/klipper
./klipper/scripts/install-octopi.sh
```

to

```
git clone  https://github.com/markniu/klipper.git
chmod 777 ./klipper/scripts/*
./klipper/scripts/install-octopi.sh
```
other stepps are the same as offical klipper documents: https://www.klipper3d.org/Installation.html