### Config file

#### Text Config File

Text config files are any files that *DO NOT* have a .xml file extension.

The config file is just a simple text file containing 1 fully qualified URL per line. 
e.g.

    http://www.google.com/
    http://www.github.com/
	
#### Xml Config File

Xml config files are any files that *DO* have a .xml file extension.

The format is at a basic level is as follows:-

	<?xml version="1.0" encoding="utf-8" ?> 
	<checks>
		<check>
			<url>http://www.yahoo.com/</url>
		</check>
		<check>
			<url>http://www.google.com/</url>
		</check>
		<check>
			<url>http://www.github.com/</url>
		</check>
		<check>
			<url>http://www.bbc.co.uk/</url>
		</check>
	</checks>
	
This behaves in exactly the same way as the File Config and so is not really worth the extra typing. However, the Xml format does allow you to do a lot more.

##### Positive Content Checks

By adding positive content checks you can cause a check to be marked as a failure should some content not be present in the source HTML returned.

	<?xml version="1.0" encoding="utf-8" ?> 
	<checks>
		<check>
			<url>http://www.yahoo.com/</url>
			<content>
				<positive>yahoo</positive>
			</content>
		</check>
	</checks>
	
You can have as many content checks as you like.

##### Negative Content Checks

By adding negative content checks you can cause a check to be marked as a failure should some content be present in the source HTML returned.

	<?xml version="1.0" encoding="utf-8" ?> 
	<checks>
		<check>
			<url>http://www.yahoo.com/</url>
			<content>
				<positive>yahoo</positive>
				<negative>qwerty</negative>
			</content>
		</check>
	</checks>

You can have as many content checks as you like.