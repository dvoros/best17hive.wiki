# Setting up your computer

We're going to use DBeaver to connect to Hive. Since the Hive service is not
available from outside the cluster, we'll need to open an SSH tunnel.

## SSH access

### Windows users

Download putty from here: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Get the standalone putty.exe for the platform you're using.

After starting putty, create a new session with:
 - Host name: veszprem17-ssh.azurehdinsight.net
 - Port: 22

If you press the Save button, you won't have to type these again after restarting
putty.

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/putty01.png]]

Then go to Connection/SSH/Tunnels and add a new tunnel with:
 - Source port: 10001
 - Destination: localhost:10001

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/putty02.png]]

If you click Open now, you should see a terminal window asking for a username
(`sshuser`) and password (`**********`). If you've successfully entered both,
you should see the following prompt where we will issue shell commands:

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/putty03.png]]

### Linux/MacOSX users

Open a terminal window an issue the following command:

```
ssh -L10001:localhost:10001 sshuser@veszprem17-ssh.azurehdinsight.net -4
```

## DBeaver

Get DBeaver from here: https://dbeaver.jkiss.org/download/

Windows users should choose from the ones with JRE.

After installing and starting DBeaver, you'll have to add a new driver. To do
that, click on the small Driver Manager icon on the left and press the New
button. Enter the following:

- Class name: `org.apache.hive.jdbc.HiveDriver`
- URL template: `jdbc:hive2://{host}[:{port}][/{database}]`
- Default port: `10001`

Download the Hive JDBC driver from here and add it with the Add File button:
https://s3.eu-central-1.amazonaws.com/hive-workshop/hive-jdbc-2.1.0.2.6.0.2-76-standalone.jar

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/dbeaver01.png]]

Now create a new connection using the connection type you've just created with
the following:
 - JDBC URL: `jdbc:hive2://localhost:10001/default;transportMode=http`

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/dbeaver02.png]]

Click Next and then Finish. Now double click the connection on the left and
you should get an empty SQL window where you can issue Hive commands. Execute
the following with `Ctrl + Enter`:

```
SELECT 1;
```
