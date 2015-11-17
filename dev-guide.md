# Developer guide

## Kotlin
Install Kotlin plugin for your Android Studio. See instructions [here](https://kotlinlang.org/#get-kotlin) and tutorial how to [use Java and Kotlin in same project](https://kotlinlang.org/docs/tutorials/mixing-java-kotlin-intellij.html).

## Git
### Add remote
After you checkout your own fork, add new remote called `vilnius` like this:

```
git remote add vilnius git@github.com:vilnius/tvarkau-vilniu.git
```

So you'd get such list:
```
vilius@vilnius:~/dev/vilnius/tvarkau-vilniu[master]$ git remote -v
origin  git@github.com:ViliusKraujutis/tvarkau-vilniu.git (fetch)
origin  git@github.com:ViliusKraujutis/tvarkau-vilniu.git (push)
vilnius git@github.com:vilnius/tvarkau-vilniu.git (fetch)
vilnius git@github.com:vilnius/tvarkau-vilniu.git (push)
vilius@vilnius:~/dev/vilnius/tvarkau-vilniu[master]$ 
```

Then you'll be able to pull latest code from our parent repository like this:

```
git pull vilnius master
```