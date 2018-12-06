Welcome to the movisens wiki!

1. Add dependency:  implementation project(':movisenslibrary')
2. Go to setting.gradle file past  
'include ':movisenslibrary'
project(':movisenslibrary').projectDir = new File('.', '../movisenslibrary')' > 
 3. add 
allprojects {
    repositories {
        google()
        jcenter()
        maven { url "https://jitpack.io" }
    }
}

