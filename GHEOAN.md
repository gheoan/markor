v2.14.1 has some performance improvements

fdroid does
gradle assembleFlavorDefaultRelease
sed -i -e 's/-XX:MaxPermSize=512m//' ../gradle.properties

./gradlew assembleFlavorDefaultRelease -x lint
./gradlew assembleFlavorAtestDebug -x lint