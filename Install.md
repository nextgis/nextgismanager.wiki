cd ~

git clone git@github.com:nextgis/nextgismanager.git

apt-get install cmake cmake-qt-gui

apt-get install libcairo-dev libcurl4-openssl-dev

Для интеграции с Unity:

apt-get install libdbusmenu-glib-deb

apt-get install dee-tools libgdal-dev libgeos-dev libgtk2.0-dev libssl-dev libpq-dev libproj-dev libunity-dev libwxgtk3.0-dev

cmake-gui

*Browse Source: nextgismanager folder
*Browse Build: nextgismanager/build
*grouped: check
*advanced: check

Configure

*Unix Makefiles
*Use default native compilers

wxGIS:

*catalog +
*desktop +
*geoprocessing +
*geoproceddingui +
*taskmanager -
*gtk iintegration +
*unity +
*portable -
*curl +
*email +
*gnm -
*geos +
*openssl +
*postgres +
*proj +

Configure

(у меня красными оказались GEOS, OPENSSL, PROJ, POSTGRES)

открывать все группы и смотреть правильно ли cmake пути определил (Ungrouped Entries, CAIRO)

в CMAKE в CMAKE_BUILD_TYPE надо поставить Release

Configure

(краснота уходит)

Раскрыть все параметры, не должно быть NOTFOUND кроме GDAL_DEBUG и пары-тройки параметров в GTK

Консоль

```
cd nextgismanager/build
make
```

sudo make install

sudo ldconfig

/usr/local/bin/wxgiscat