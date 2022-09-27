<TsGui LiveData="TRUE">
<Height>330</Height>
<Width>500</Width>
<!-- <ShowGridLines/> -->
<HardwareEval/>
<Heading>
<!-- <Title>TsGui</Title>
		<Text>Task Sequence GUI base config</Text>
		<Bg-Color>#ff0000</Bg-Color>
		<Image>
			<File>avatar.jpg</File>
			<Width>70</Width>
			<Height>50</Height>
			<Stretch>None</Stretch>
		</Image>
		<TextColor>#ff0000</TextColor> -->
<Formatting>
<Height>70</Height>
<Label>
<Width>100</Width>
<Font>
<Weight>Normal</Weight>
<!--  Options available: Normal, Bold, ExtraBold, Light  -->
<Size>11</Size>
<Style>Normal</Style>
<!--  Options available: Normal, Italic, Oblique  -->
<Color>White</Color>
</Font>
</Label>
<Control>
<Width>120</Width>
<Font>
<Weight>Normal</Weight>
<!--  Options available: Normal, Bold, ExtraBold, Light  -->
<Size>11</Size>
<Style>Normal</Style>
<!--  Options available: Normal, Italic, Oblique  -->
<Color>Black</Color>
</Font>
</Control>
</Formatting>
<Row>
<Column>
<Width>250</Width>
<GuiOption Type="ComputerName">
<SetValue> </SetValue>
<Formatting>
<Margin>2,12,2,2</Margin>
<Control> </Control>
</Formatting>
</GuiOption>
</Column>
<Column>
<Width>250</Width>
<GuiOption Type="Image">
<Image>
<File>TsGui-TextLogo1.png</File>
<Height>50</Height>
<Stretch>Uniform</Stretch>
</Image>
<Formatting>
<Width>250</Width>
<LeftCellWidth>100</LeftCellWidth>
<RightCellWidth>125</RightCellWidth>
<Control>
<HorizontalAlignment>Right</HorizontalAlignment>
<!--  Options available: Left, Right, Center, Stretch  -->
</Control>
</Formatting>
</GuiOption>
</Column>
</Row>
</Heading>
<!--  Buttons config  -->
<Buttons>
<Formatting>
<CornerRadius>3</CornerRadius>
</Formatting>
</Buttons>
<!--  Panes config  -->
<LeftPane>
<Width>50</Width>
<Image>
<File>water.jpg</File>
<Width>50</Width>
<!-- <Height>170</Height> -->
<Stretch>UniformToFill</Stretch>
</Image>
</LeftPane>
<!--  *** Pages ***  -->
<Page>
<Formatting>
<Width>110</Width>
</Formatting>
<Row>
<Column>
<Formatting>
<LeftCellWidth>110</LeftCellWidth>
<RightCellWidth>120</RightCellWidth>
</Formatting>
<GuiOption Type="Heading">
<Label>Core Applications</Label>
<Bold/>
</GuiOption>
<GuiOption Type="CheckBox">
<Variable>App_Office</Variable>
<Label>Office</Label>
<HAlign>left</HAlign>
<Checked/>
</GuiOption>
<GuiOption Type="CheckBox">
<Variable>App_NotePad</Variable>
<Label>NotePad++</Label>
<HAlign>left</HAlign>
</GuiOption>
<GuiOption Type="DropDownList" NoDefaultValue="FALSE">
<!--  The NoSelectionMessage element overrides the default "Please select a value" text when nothing is selected by the user  -->
<NoSelectionMessage>Please select language</NoSelectionMessage>
<Variable>UILanguage</Variable>
<Label>OS Language:</Label>
<DefaultValue>en-US</DefaultValue>
<Option>
<Text>English (US)</Text>
<Value>en-US</Value>
</Option>
<Option>
<Text>English (UK)</Text>
<Value>en-GB</Value>
</Option>
<Option>
<Text>French (Canada)</Text>
<Value>fr-CA</Value>
</Option>
<Option>
<Text>French (France)</Text>
<Value>fr-FR</Value>
</Option>
<Option>
<Text>Spanish (Spain)</Text>
<Value>es-ES</Value>
</Option>
<Option>
<Text>Portuguese (Brazil)</Text>
<Value>pt-BR</Value>
</Option>
<Option>
<Text>Russian (Russia)</Text>
<Value>ru-RU</Value>
</Option>
<Option>
<Text>Chinese (PRC)</Text>
<Value>zh-CN</Value>
</Option>
<Option>
<Text>Chinese (Taiwan)</Text>
<Value>zh-CH</Value>
</Option>
</GuiOption>
<GuiOption Type="DropDownList" NoDefaultValue="FALSE">
<!--  The NoSelectionMessage element overrides the default "Please select a value" text when nothing is selected by the user  -->
<NoSelectionMessage>Please select language</NoSelectionMessage>
<Variable>UserLocale</Variable>
<Label>Time and Currency:</Label>
<DefaultValue>en-US</DefaultValue>
<Option>
<Text>English (US)</Text>
<Value>en-US</Value>
</Option>
<Option>
<Text>English (UK)</Text>
<Value>en-GB</Value>
</Option>
<Option>
<Text>French (Canada)</Text>
<Value>fr-CA</Value>
</Option>
<Option>
<Text>French (France)</Text>
<Value>fr-FR</Value>
</Option>
<Option>
<Text>Spanish (Spain)</Text>
<Value>es-ES</Value>
</Option>
<Option>
<Text>Spanish (Latin American)</Text>
<Value>es-419</Value>
</Option>
<Option>
<Text>Spanish (Argentina)</Text>
<Value>es-AR</Value>
</Option>
<Option>
<Text>Spanish (Bolivia)</Text>
<Value>es-BO</Value>
</Option>
<Option>
<Text>Spanish (Chile)</Text>
<Value>es-CL</Value>
</Option>
<Option>
<Text>Spanish (Colombia)</Text>
<Value>es-CO</Value>
</Option>
<Option>
<Text>Spanish (Honduras)</Text>
<Value>es-HN</Value>
</Option>
<Option>
<Text>Spanish (Mexico)</Text>
<Value>es-MX</Value>
</Option>
<Option>
<Text>Spanish (Paraguay)</Text>
<Value>es-PY</Value>
</Option>
<Option>
<Text>Spanish (Uruguay)</Text>
<Value>es-UY</Value>
</Option>
<Option>
<Text>Portuguese (Brazil)</Text>
<Value>pt-BR</Value>
</Option>
<Option>
<Text>Russian (Russia)</Text>
<Value>ru-RU</Value>
</Option>
<Option>
<Text>Chinese (PRC)</Text>
<Value>zh-CN</Value>
</Option>
<Option>
<Text>Chinese (Taiwan)</Text>
<Value>zh-CH</Value>
</Option>
</GuiOption>
<GuiOption Type="DropDownList" NoDefaultValue="FALSE">
<!--  The NoSelectionMessage element overrides the default "Please select a value" text when nothing is selected by the user  -->
<NoSelectionMessage>Please select keyboard</NoSelectionMessage>
<Variable>KeyboardLocale</Variable>
<Label>Keyboard:</Label>
<DefaultValue>0409:00000409</DefaultValue>
<Option>
<Text>English (US)</Text>
<Value>0409:00000409</Value>
</Option>
<Option>
<Text>English (UK)</Text>
<Value>0809:00000809</Value>
</Option>
<Option>
<Text>Bulgarian (BG)</Text>
<Value>0402:00030402;0409:00000409</Value>
</Option>
<Option>
<Text>French (Canada)</Text>
<Value>0c0c:00011009;0409:00000409</Value>
</Option>
<Option>
<Text>French (France)</Text>
<Value>040C:0000040c;0409:00000409</Value>
</Option>
<Option>
<Text>French (Swiss)</Text>
<Value>100c:0000100c;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Spain)</Text>
<Value>0C0A:0000040a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Latin America)</Text>
<Value>580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Argentina)</Text>
<Value>2c0a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Bolivia)</Text>
<Value>400a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Chile)</Text>
<Value>340a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Colombia)</Text>
<Value>240a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Honduras)</Text>
<Value>480a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Mexico)</Text>
<Value>080a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Paraguay)</Text>
<Value>3c0a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Spanish (Uruguay)</Text>
<Value>380a:0000080a;580a:0000080a;0409:00000409</Value>
</Option>
<Option>
<Text>Portuguese (Brazil - ABNT2)</Text>
<Value>0416:00010416;0409:00000409</Value>
</Option>
<Option>
<Text>Russian (Russia)</Text>
<Value>0419:00000419;0409:00000409</Value>
</Option>
<Option>
<Text>Chinese (PRC)</Text>
<Value>0804:{81D4E9C9-1D3B-41BC-9E6C-4B40BF79E35E}{FA550B04-5AD7-411f-A5AC-CA038EC515D7};0409:00000409</Value>
</Option>
<Option>
<Text>Chinese (Taiwan)</Text>
<Value>0404:{B115690A-EA02-48D5-A231-E3578D2FDF80}{B2F9C502-1742-11D4-9790-0080C882687E};0409:00000409</Value>
</Option>
</GuiOption>
<GuiOption Type="DropDownList" NoDefaultValue="FALSE">
<!--  The NoSelectionMessage element overrides the default "Please select a value" text when nothing is selected by the user  -->
<NoSelectionMessage>Please select something</NoSelectionMessage>
<Variable>OSDTimeZone</Variable>
<Label>TimeZone:</Label>
<DefaultValue>Eastern Standard Time</DefaultValue>
<Option>
<Text>(UTC-12:00) International Date Line West</Text>
<Value>Dateline Standard Time</Value>
</Option>
<Option>
<Text>(UTC-11:00) Coordinated Universal Time-11</Text>
<Value>UTC-11</Value>
</Option>
<Option>
<Text>(UTC-10:00) Aleutian Islands</Text>
<Value>Aleutian Standard Time</Value>
</Option>
<Option>
<Text>(UTC-10:00) Hawaii</Text>
<Value>Hawaiian Standard Time</Value>
</Option>
<Option>
<Text>(UTC-09:30) Marquesas Islands</Text>
<Value>Marquesas Standard Time</Value>
</Option>
<Option>
<Text>(UTC-09:00) Alaska</Text>
<Value>Alaskan Standard Time</Value>
</Option>
<Option>
<Text>(UTC-09:00) Coordinated Universal Time-09</Text>
<Value>UTC-09</Value>
</Option>
<Option>
<Text>(UTC-08:00) Baja California</Text>
<Value>Pacific Standard Time (Mexico)</Value>
</Option>
<Option>
<Text>(UTC-08:00) Coordinated Universal Time-08</Text>
<Value>UTC-08</Value>
</Option>
<Option>
<Text>(UTC-08:00) Pacific Time (US and Canada)</Text>
<Value>Pacific Standard Time</Value>
</Option>
<Option>
<Text>(UTC-07:00) Arizona</Text>
<Value>US Mountain Standard Time</Value>
</Option>
<Option>
<Text>(UTC-07:00) Chihuahua, La Paz, Mazatlan</Text>
<Value>Mountain Standard Time (Mexico)</Value>
</Option>
<Option>
<Text>(UTC-07:00) Mountain Time (US and Canada)</Text>
<Value>Mountain Standard Time</Value>
</Option>
<Option>
<Text>(UTC-06:00) Central America</Text>
<Value>Central America Standard Time</Value>
</Option>
<Option>
<Text>(UTC-06:00) Central Time (US and Canada)</Text>
<Value>Central Standard Time</Value>
</Option>
<Option>
<Text>(UTC-06:00) Easter Island</Text>
<Value>Easter Island Standard Time</Value>
</Option>
<Option>
<Text>(UTC-06:00) Guadalajara, Mexico City, Monterrey</Text>
<Value>Central Standard Time (Mexico)</Value>
</Option>
<Option>
<Text>(UTC-06:00) Saskatchewan</Text>
<Value>Canada Central Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Bogota, Lima, Quito, Rio Branco</Text>
<Value>SA Pacific Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Chetumal</Text>
<Value>Eastern Standard Time (Mexico)</Value>
</Option>
<Option>
<Text>(UTC-05:00) Eastern Time (US and Canada)</Text>
<Value>Eastern Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Haiti</Text>
<Value>Haiti Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Havana</Text>
<Value>Cuba Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Indiana (East)</Text>
<Value>US Eastern Standard Time</Value>
</Option>
<Option>
<Text>(UTC-05:00) Turks and Caicos</Text>
<Value>Turks And Caicos Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Asuncion</Text>
<Value>Paraguay Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Atlantic Time (Canada)</Text>
<Value>Atlantic Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Caracas</Text>
<Value>Venezuela Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Cuiaba</Text>
<Value>Central Brazilian Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Georgetown, La Paz, Manaus, San Juan</Text>
<Value>SA Western Standard Time</Value>
</Option>
<Option>
<Text>(UTC-04:00) Santiago</Text>
<Value>Pacific SA Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:30) Newfoundland</Text>
<Value>Newfoundland Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Araguaina</Text>
<Value>Tocantins Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Brasilia</Text>
<Value>E. South America Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Cayenne, Fortaleza</Text>
<Value>SA Eastern Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) City of Buenos Aires</Text>
<Value>Argentina Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Greenland</Text>
<Value>Greenland Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Montevideo</Text>
<Value>Montevideo Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Punta Arenas</Text>
<Value>Magallanes Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Saint Pierre and Miquelon</Text>
<Value>Saint Pierre Standard Time</Value>
</Option>
<Option>
<Text>(UTC-03:00) Salvador</Text>
<Value>Bahia Standard Time</Value>
</Option>
<Option>
<Text>(UTC-02:00) Coordinated Universal Time-02</Text>
<Value>UTC-02</Value>
</Option>
<Option>
<Text>(UTC-01:00) Azores</Text>
<Value>Azores Standard Time</Value>
</Option>
<Option>
<Text>(UTC-01:00) Cabo Verde Is.</Text>
<Value>Cape Verde Standard Time</Value>
</Option>
<Option>
<Text>(UTC) Coordinated Universal Time</Text>
<Value>UTC</Value>
</Option>
<Option>
<Text>(UTC+00:00) Dublin, Edinburgh, Lisbon, London</Text>
<Value>GMT Standard Time</Value>
</Option>
<Option>
<Text>(UTC+00:00) Monrovia, Reykjavik</Text>
<Value>Greenwich Standard Time</Value>
</Option>
<Option>
<Text>(UTC+00:00) Sao Tome</Text>
<Value>Sao Tome Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) Casablanca</Text>
<Value>Morocco Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna</Text>
<Value>W. Europe Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) Belgrade, Bratislava, Budapest, Ljubljana, Prague</Text>
<Value>Central Europe Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) Brussels, Copenhagen, Madrid, Paris</Text>
<Value>Romance Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) Sarajevo, Skopje, Warsaw, Zagreb</Text>
<Value>Central European Standard Time</Value>
</Option>
<Option>
<Text>(UTC+01:00) West Central Africa</Text>
<Value>W. Central Africa Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Amman</Text>
<Value>Jordan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Athens, Bucharest</Text>
<Value>GTB Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Beirut</Text>
<Value>Middle East Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Cairo</Text>
<Value>Egypt Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Chisinau</Text>
<Value>E. Europe Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Damascus</Text>
<Value>Syria Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Gaza, Hebron</Text>
<Value>West Bank Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Harare, Pretoria</Text>
<Value>South Africa Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Helsinki, Kyiv, Riga, Sofia, Tallinn, Vilnius</Text>
<Value>FLE Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Jerusalem</Text>
<Value>Israel Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Kaliningrad</Text>
<Value>Kaliningrad Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Khartoum</Text>
<Value>Sudan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Tripoli</Text>
<Value>Libya Standard Time</Value>
</Option>
<Option>
<Text>(UTC+02:00) Windhoek</Text>
<Value>Namibia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Baghdad</Text>
<Value>Arabic Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Istanbul</Text>
<Value>Turkey Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Kuwait, Riyadh</Text>
<Value>Arab Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Minsk</Text>
<Value>Belarus Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Moscow, St. Petersburg</Text>
<Value>Russian Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:00) Nairobi</Text>
<Value>E. Africa Standard Time</Value>
</Option>
<Option>
<Text>(UTC+03:30) Tehran</Text>
<Value>Iran Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Abu Dhabi, Muscat</Text>
<Value>Arabian Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Astrakhan, Ulyanovsk</Text>
<Value>Astrakhan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Baku</Text>
<Value>Azerbaijan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Izhevsk, Samara</Text>
<Value>Russia Time Zone 3</Value>
</Option>
<Option>
<Text>(UTC+04:00) Port Louis</Text>
<Value>Mauritius Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Saratov</Text>
<Value>Saratov Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Tbilisi</Text>
<Value>Georgian Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Volgograd</Text>
<Value>Volgograd Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:00) Yerevan</Text>
<Value>Caucasus Standard Time</Value>
</Option>
<Option>
<Text>(UTC+04:30) Kabul</Text>
<Value>Afghanistan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:00) Ashgabat, Tashkent</Text>
<Value>West Asia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:00) Ekaterinburg</Text>
<Value>Ekaterinburg Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:00) Islamabad, Karachi</Text>
<Value>Pakistan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:00) Qyzylorda</Text>
<Value>Qyzylorda Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi</Text>
<Value>India Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:30) Sri Jayawardenepura</Text>
<Value>Sri Lanka Standard Time</Value>
</Option>
<Option>
<Text>(UTC+05:45) Kathmandu</Text>
<Value>Nepal Standard Time</Value>
</Option>
<Option>
<Text>(UTC+06:00) Astana</Text>
<Value>Central Asia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+06:00) Dhaka</Text>
<Value>Bangladesh Standard Time</Value>
</Option>
<Option>
<Text>(UTC+06:00) Omsk</Text>
<Value>Omsk Standard Time</Value>
</Option>
<Option>
<Text>(UTC+06:30) Yangon (Rangoon)</Text>
<Value>Myanmar Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Bangkok, Hanoi, Jakarta</Text>
<Value>SE Asia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Barnaul, Gorno-Altaysk</Text>
<Value>Altai Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Hovd</Text>
<Value>W. Mongolia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Krasnoyarsk</Text>
<Value>North Asia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Novosibirsk</Text>
<Value>N. Central Asia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+07:00) Tomsk</Text>
<Value>Tomsk Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Beijing, Chongqing, Hong Kong, Urumqi</Text>
<Value>China Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Irkutsk</Text>
<Value>North Asia East Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Kuala Lumpur, Singapore</Text>
<Value>Singapore Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Perth</Text>
<Value>W. Australia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Taipei</Text>
<Value>Taipei Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:00) Ulaanbaatar</Text>
<Value>Ulaanbaatar Standard Time</Value>
</Option>
<Option>
<Text>(UTC+08:45) Eucla</Text>
<Value>Aus Central W. Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:00) Chita</Text>
<Value>Transbaikal Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:00) Osaka, Sapporo, Tokyo</Text>
<Value>Tokyo Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:00) Pyongyang</Text>
<Value>North Korea Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:00) Seoul</Text>
<Value>Korea Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:00) Yakutsk</Text>
<Value>Yakutsk Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:30) Adelaide</Text>
<Value>Cen. Australia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+09:30) Darwin</Text>
<Value>AUS Central Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:00) Brisbane</Text>
<Value>E. Australia Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:00) Canberra, Melbourne, Sydney</Text>
<Value>AUS Eastern Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:00) Guam, Port Moresby</Text>
<Value>West Pacific Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:00) Hobart</Text>
<Value>Tasmania Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:00) Vladivostok</Text>
<Value>Vladivostok Standard Time</Value>
</Option>
<Option>
<Text>(UTC+10:30) Lord Howe Island</Text>
<Value>Lord Howe Standard Time</Value>
</Option>
<Option>
<Text>(UTC+11:00) Bougainville Island</Text>
<Value>Bougainville Standard Time</Value>
</Option>
<Option>
<Text>(UTC+11:00) Chokurdakh</Text>
<Value>Russia Time Zone 10</Value>
</Option>
<Option>
<Text>(UTC+11:00) Magadan</Text>
<Value>Magadan Standard Time</Value>
</Option>
<Option>
<Text>(UTC+11:00) Norfolk Island</Text>
<Value>Norfolk Standard Time</Value>
</Option>
<Option>
<Text>(UTC+11:00) Sakhalin</Text>
<Value>Sakhalin Standard Time</Value>
</Option>
<Option>
<Text>(UTC+11:00) Solomon Is., New Caledonia</Text>
<Value>Central Pacific Standard Time</Value>
</Option>
<Option>
<Text>(UTC+12:00) Anadyr, Petropavlovsk-Kamchatsky</Text>
<Value>Russia Time Zone 11</Value>
</Option>
<Option>
<Text>(UTC+12:00) Auckland, Wellington</Text>
<Value>New Zealand Standard Time</Value>
</Option>
<Option>
<Text>(UTC+12:00) Coordinated Universal Time+12</Text>
<Value>UTC+12</Value>
</Option>
<Option>
<Text>(UTC+12:00) Fiji</Text>
<Value>Fiji Standard Time</Value>
</Option>
<Option>
<Text>(UTC+12:45) Chatham Islands</Text>
<Value>Chatham Islands Standard Time</Value>
</Option>
<Option>
<Text>(UTC+13:00) Coordinated Universal Time+13</Text>
<Value>UTC+13</Value>
</Option>
<Option>
<Text>(UTC+13:00) Nuku’alofa</Text>
<Value>Tonga Standard Time</Value>
</Option>
<Option>
<Text>(UTC+13:00) Samoa</Text>
<Value>Samoa Standard Time</Value>
</Option>
<Option>
<Text>(UTC+14:00) Kiritimati Island</Text>
<Value>Line Islands Standard Time</Value>
</Option>
</GuiOption>
</Column>
<Column>
<Width>30</Width>
</Column>
<Column>
<Formatting>
<Width>150</Width>
<LeftCellWidth>130</LeftCellWidth>
<RightCellWidth>20</RightCellWidth>
</Formatting>
<GuiOption Type="Heading">
<Label>System readiness </Label>
<Bold/>
</GuiOption>
<GuiOption Type="TrafficLight">
<Variable>Compliance_InstalledMemory</Variable>
<Label>Installed Memory: </Label>
<PopupShowValue>FALSE</PopupShowValue>
<GetValue>
<Query Type="Wmi">
<Wql>SELECT TotalPhysicalMemory from Win32_ComputerSystem</Wql>
<Property Name="TotalPhysicalMemory">
<Calculate DecimalPlaces="0">VALUE/1073741824</Calculate>
</Property>
<Separator/>
</Query>
</GetValue>
<Compliance>
<Message>8GB memory is recommended.\r\nMinimum memory is 4GB</Message>
<OK>
<Rule Type="GreaterThanOrEqualTo">2</Rule>
</OK>
<Warning>
<Rule Type="LessThan">1</Rule>
</Warning>
<Error>
<Rule Type="LessThan">1</Rule>
</Error>
<Invalid>
<Rule Type="LessThan">1</Rule>
</Invalid>
</Compliance>
</GuiOption>
<!--  Option to check whether the device is connected to power  -->
<GuiOption Type="TrafficLight">
<Variable>Compliance_PowerStatus</Variable>
<Label>Power connection</Label>
<ShowComplianceValue>FALSE</ShowComplianceValue>
<SetValue>
<Query Type="Wmi">
<Wql>SELECT BatteryStatus FROM Win32_Battery</Wql>
<Property Name="BatteryStatus"/>
<Separator/>
</Query>
</SetValue>
<Compliance>
<Message>Please connect the power</Message>
<DefaultState>Warning</DefaultState>
<OK>
<Rule Type="Contains">2</Rule>
<Rule Type="Equals">*NULL</Rule>
</OK>
</Compliance>
</GuiOption>
<GuiOption Type="TrafficLight">
<Variable>Compliance_WifiStatus</Variable>
<Label>Wifi disconnected: </Label>
<PopupShowValue>FALSE</PopupShowValue>
<GetValue>
<Query Type="Wmi">
<Wql>SELECT * FROM Win32_NetworkAdapter WHERE (AdapterType="Ethernet 802.3") AND (NetConnectionStatus=2)</Wql>
<Property Name="Name"/>
<Separator/>
</Query>
</GetValue>
<Compliance>
<Message>Please disconnect the wifi</Message>
<DefaultState>Warning</DefaultState>
<Invalid>
<Rule Type="Contains">Wireless</Rule>
<Rule Type="Contains">Wifi</Rule>
<Rule Type="Contains">WLAN</Rule>
</Invalid>
</Compliance>
</GuiOption>
<GuiOption Type="Heading"/>
<GuiOption Type="ComplianceRefreshButton">
<Formatting>
<LeftCellWidth>20</LeftCellWidth>
<RightCellWidth>130</RightCellWidth>
<Control>
<HorizontalAlignment>Right</HorizontalAlignment>
</Control>
</Formatting>
<HAlign>left</HAlign>
</GuiOption>
</Column>
</Row>
</Page>
</TsGui>