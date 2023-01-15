# Marcel - a language built for Android but runnable on any JVM


Marcel is a programming language built with the following goals in mind:
- Being simple not too verbose allowing to write programs quickly
- Runnable on Android (once compiled to Dalvik/Dx bytecode)
- Have integration with Android APIs (will come later)

It compiles to Java 8 bytecode and is guaranteed to work on Android. 

Some integrations with Android APIs should come at some point (e.g. send SMS from a Marcel script, run a Marcel script on the background with Android's [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) and notify you once the work is finished)

Its features are inspired from many langages such as Groovy, Kotlin, Vlang and Perl.