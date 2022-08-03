Windows 11 Font list  
https://docs.microsoft.com/en-us/typography/fonts/windows_11_font_list  

ListBoxなどのコレクション系の表示内容のフォントを指定する場合  
（XAMLの基本を理解していないと検索しても中々答えにたどり着けなかった）  

```XAML
<ListBox ItemsSource="{x:Bind _MidiMapNoteList, Mode=OneWay}">
	<ListBox.ItemTemplate>
    		<DataTemplate x:DataType="x:String">
		        <TextBlock Text="{x:Bind}" FontFamily="MS Gothic" />
		</DataTemplate>
	</ListBox.ItemTemplate>
</ListBox>
```
<img width="298" alt="image" src="https://user-images.githubusercontent.com/97685486/182577433-aa0c7f08-4b7f-47c2-80d9-7b350c01ff11.png">

