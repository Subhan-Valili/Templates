Docker Commands for CMD!
1. docker images: Kompüterində olan bütün yüklənmiş imicləri göstərir.
2. docker pull <image_adi>: Docker Hub-dan (məsələn, Python və ya MySQL) ən son versiyanı yükləyir.
3. docker rmi <image_id>: Artıq lazım olmayan imici silir.
4. docker ps: Hal-hazırda işləyən konteynerləri göstərir.
5. docker ps -a: İstər işləyən, istərsə də dayanmış bütün konteynerləri siyahıya alır.
6. docker stop <id_və_ya_ad>: İşləyən konteyneri təhlükəsiz şəkildə dayandırır.
7. docker-compose up -d: Konteynerləri arxa planda (detached) işə salır. Terminalın boş qalır, tətbiq isə arxada işləyir.
8. docker-compose up --build: Kodda dəyişiklik etmisənsə, bu komanda imicləri yenidən yığır (rebuild) və konteynerləri yeniləyir. Müəllim üçün ən vacib komanda budur.
9. docker-compose down: Bütün konteynerləri dayandırır və onları silir. Həmçinin yaratdığı şəbəkələri (networks) də təmizləyir.
10. docker-compose ps: Yalnız həmin qovluqdakı compose faylı ilə bağlı olan konteynerlərin vəziyyətini göstərir.
11. docker-compose logs -f: Bütün servislərin (həm DB, həm App) loglarını eyni terminalda canlı izləmək üçün.

Spring Boot Apini dockerize etmek!
1. Dockerhubdan qeydiyyatdan kecirik!
2. Dockerfile yaradiriq root app də!
3. App-in jar filesini yaradiriq!
4. Sonra Imagesini build edirik!
5. En Sonda Dockerhub-a push edirik!

Terminal Kodlari:
1. docker login
2. docker build -t <senin_username>/<repository_adi>:<tag> . (subhan2007/demo-app:v1.0 .)
3. docker tag my-api subhan2007/demo-app:v1 -> movcud imageni basqa adla tag etmek
4. docker push subhan2007/demo-app:v1