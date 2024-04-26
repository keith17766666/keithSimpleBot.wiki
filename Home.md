Welcome to the keith Simple Bot wiki!

# Setup
```gradle
repositories {
    mavenCentral()
    maven {
        setUrl("https://jitpack.io")
    }
}
dependencies {
    // other dependencies...
    implementation("net.dv8tion:JDA:${jdaVersion}")
    implementation("dev.arbjerg:lavaplayer:${lavaPlayerVersion}")
    implementation("org.slf4j:slf4j-api:${loggerVersion}")
    implementation("com.github.keith17766666:keithSimpleBot:${simpleBotVersion}")
}
```

# How to run?
Set your Token in the first of args and run it, if you see "keith's bot started", that mean your bot started!