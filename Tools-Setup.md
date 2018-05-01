## ktlint
ktlint was configured in c47f5d7. The setup uses [Spotless](https://github.com/diffplug/spotless), which is a general tool for linters. The reason that Spotless was used is that its Gradle plugin looks way more developed and maintained than ktlint's own (unofficial) plugins.

ktlint enforces the Kotlin style guide. You can configure IntelliJ to conform to this style using the following instructions:

![Enforcing Kotling style guide in IntelliJ](https://user-images.githubusercontent.com/13442533/39429721-146c3db6-4c8c-11e8-9345-b6b04a92762c.png)

ktlint has two tasks: `spotlessCheck` and `spotlessApply`. The former checks that the code conforms to the required style, and the latter changes the code to conform. The `spotlessCheck` is executed as part of `gradle check`, and results in build warnings.
