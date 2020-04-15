# Format java code using google-java-format Intellij Plugin
Intellij setup (Make editor style and reformat code match google code format style)
1. Follow README.md from [google-java-format git project](https://github.com/google/google-java-format) to install google-code-format intellij plugin and enable it, and import intellij [java google style](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) file and import it
2. To enable 'format on save', install "Save Action" plugin.
	* check "Reformat file"
	* Add file path exclusions app/.* so that javascript/typescript files are not affected
![](https://user-images.githubusercontent.com/4500007/79066574-a1af4b00-7ceb-11ea-8b27-a45f933893c7.png)
# Format frontend code using Intellij Prettier plugin
1. Install prettier plugin - this will allow Ctrl-Shift-Alt-P hotkey to format code
2. Install File Watcher plugin - this will enable format-on-save 
3. Configure file watcher to watch Type Script, Javascrpt, and SCSS files
![](https://user-images.githubusercontent.com/4500007/79066579-a4aa3b80-7ceb-11ea-93f4-f382b41ecb22.png)
![](https://user-images.githubusercontent.com/4500007/79066582-a673ff00-7ceb-11ea-9a98-b6d62adf91c4.png)

# Tslint in Intellij
Ensure  tslint  is enabled in Intellij
![](https://user-images.githubusercontent.com/4500007/79288095-62a21500-7ef8-11ea-9c20-30d7d784ca76.png)





