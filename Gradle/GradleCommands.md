1. ./gradlew build – Layihəni tam yığır, testləri işə salır və /build/libs qovluğunda .jar faylı yaradır.
2. ./gradlew clean – Əvvəlki yığımdan qalan bütün müvəqqəti faylları və /build qovluğunu silir. Təmiz bir başlanğıc üçün idealdır.
3. ./gradlew clean build – Əvvəlki build fayllarını silir və layihəni sıfırdan yenidən yığır. Ən çox istifadə olunan kombinasiyadır.
4. ./gradlew clean build -x test