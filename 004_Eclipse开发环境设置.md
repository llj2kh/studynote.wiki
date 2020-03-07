# Eclipse环境设置指南  
---  
## 1. 安装完成后，运行出现错误，可以检查：  
- 是否安装了公共的JRE  
查看Java安装目录，除了JDK目录外，是否还有JRE目录，如果有则表示安装了公共的JRE，建议重新安装JDK，不安装公共的JRE。  
- 查看是否配置了classpath环境变量  
如果设置了，建议删除。  
  
## 2. 开发界面设置（Java SE 开发环境）  
- 打开透视图，即点击右上角的按钮，则弹出的对话框选择`java`选项。  
- 可以在`window`菜单中，选择`shou view`调整开发环境。  
  
## 3. Elipse首选项设置  
### 3.1 修改开发环境字体大小  
- `window`菜单下`preferences`,选择`General`--->Appearance--->Color and Fonts--->Basic--->Text Font,设置成16号字即可。  
  
### 3.2 *设置自动提示功能*  
- `window`菜单下`preferences`,选择Java--->Editor--->Content Assist--->在倒数第二个设置地方的小数点后添加26个字母（即Auto Activation处）。  
  
### 3.3 设置字符编码  
- `window`菜单下`preferences`,选择`General`--->Workspace--->Text file encoding,设置为`UTF-8`。新建工作区以后，需要记得更改。  
  
### 3.4 更改代码模板  
- `window`菜单下`preferences`,选择Java--->Code Style--->Code Templates处更改。  
  
## 4 把已有的项目导入工作区  
- file--->import...--->General--->Existing Projects into Workspace。导入的时候选中`copy projects into workspace`选项，将项目从源目录复制到当前的工作区目录。  
  
## 5 快捷键  
 #### Ctrl 系列  
- 【 Ctrl + C 】：复制  
- 【 Ctrl + D 】：定位光标，删除当前行  
- 【 Ctrl + E 】：快速显示当前 Editor 的下拉列表  
- 【 Ctrl + F 】：查找  
- 【 Ctrl + H 】：进行全局搜索  
- 【 Ctrl + J 】：查找当前选中的文本  
- 【 Ctrl + K 】：快速向下查找选定的内容  
- 【 Ctrl + L 】：定位在当前编辑器的某行  
- 【 Ctrl + M 】：最大化或最小化当前的 Edit 或 View  
- 【 Ctrl + O 】：显示类中方法和属性的大纲，能快速定位类的方法和属性  
- 【 Ctrl + Q 】：快速定位到最后一个编辑的地方  
- 【 Ctrl + S 】：保存文件  
- 【 Ctrl + T 】：快速显示当前类的继承结构  
- 【 Ctrl + V 】：粘贴  
- 【 Ctrl + X 】：剪切  
- 【 Ctrl + Y 】：重复  
- 【 Ctrl + Z 】：撤销  
- 【 Ctrl + / 】：注释当前行，再按则取消注释  
- 【 Ctrl + 鼠标停留 】：显示类和方法的源码  
- 【 Ctrl + /(小键盘) 】：显示当前类中的所有代码  
- 【 Ctrl + *(小键盘) 】：关闭当前类中的所有代码  
- 【 Ctrl + F6 】：切换到下一个编辑器  
- 【 Ctrl + F7 】：切换到下一个视图  
- 【 Ctrl + F8 】：切换到下一个透视图  
- 【 Ctrl + F11 】：运行最后一次执行的程序  
  
#### Ctrl+Shift 系列  
- 【 Ctrl + Shift + B 】：在当前行设置断点或取消设置的断点  
- 【 Ctrl + Shift + E 】：显示管理当前打开的所有 View 的管理器  
- 【 Ctrl + Shift + F 】：格式化当前代码  
- 【 Ctrl + Shift + G 】：查找类、方法和属性的引用  
- 【 Ctrl + Shift + J 】：反向查找当前选中的文本（从后往前找）  
- 【 Ctrl + Shift + K 】：快速向上查找选定的内容，和 Ctrl+K 查找的方向相反  
- 【 Ctrl + Shift + L 】：显示所有的快捷键  
- 【 Ctrl + Shift + O 】：快速地导入（import）  
- 【 Ctrl + Shift + P 】：定位到对应的匹配符  
- 【 Ctrl + Shift + R 】：查找工作空间中的所有文件（包括Java文件）  
- 【 Ctrl + Shift + S 】：保存所有  
- 【 Ctrl + Shift + T 】：查找工作空间构建路径中，可找到的 java类文件  
- 【 Ctrl + Shift + X 】：把当前选中的文本全部变成大写  
- 【 Ctrl + Shift + W 】：查找当前文件所在项目中的路径，可以快速定位到浏览器视图的位置  
- 【 Ctrl + Shift + Y 】：把当前选中的文本全部变为小写  
- 【 Ctrl + Shift + F6 】：切换到上一个编辑器  
- 【 Ctrl + Shift + F7 】：切换到上一个视图  
- 【 Ctrl + Shift + F8 】：切换到上一个透视图     
  
#### Alt 系列  
- 【 Alt + / 】：提供内容的帮助  
- 【 Alt + ← 】：向前查看历史记录  
- 【 Alt + → 】：向后查看历史记录  
- 【 Alt + ↓ 】：当前行和下面一行交互位置  
- 【 Alt + ↑ 】：当前行和上面一行交互位置  
- 【 Ctrl + Alt + ↓ 】：复制当前行到下一行  
- 【 Ctrl + Alt + ↑ 】：复制当前行到上一行  
  
#### Alt+Shift系列  
- 【 Alt + Shift + C 】：修改函数结构  
- 【 Alt + Shift + F 】：把 Class 中的 local 变量变为 field 变量  
- 【 Alt + Shift + I 】：合并变量  
- 【 Alt + Shift + L 】：抽取本地变量  
- 【 Alt + Shift + M 】：抽取方法  
- 【 Alt + Shift + R 】：重命名  
- 【 Alt + Shift + V 】：移动函数和变量  
- 【 Alt + Shift + Z 】：重构  
  
