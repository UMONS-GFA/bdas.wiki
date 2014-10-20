### List of python files and short description

#### DAStunnel.py
Acts like a proxy between a client and a remote server.
A port is opened on the locahost and every command sent to it is repeated to the remote host on the remote port.  

*Uses Netcat (Linux systems only)*

#### bridge.py

Shares a remote server serial port.

#### busconnection.py

Low-level classes used by DAS API.

#### client2.py

Interactive and automatic dialogs with nanoDAS.

#### createweekcmd.py

Creates a command file for weekly download to use with client2.py and job scheduler like cron.

#### das.py

High-level classes DAS API.

#### parsebintotxt.py (will be replaced by calls to parse_bin_to_ascii in parsedasbin.py)

Converts downloaded nanoDAS binary files to txt files.

#### parsedas.py

Functions to convert DAS data suche as downloaded nanoDAS binary files to other formats such as ascii files (plain text or '.dtm' which is the ascii format produced by the edas44 program and then imported in the mgr program).

#### parselogtotxt.py

Converts nanoDAS logs to txt files.

#### plottxt.py

Graphs 4 channels.

#### sensor.py

Pre-version of a sensor class.

#### simpleDASttytunnel.py

Shares a remote server serial port using DAS API.

#### simpleDAStunnel.py

Acts like a proxy between a client and a remote server.
A port is opened on the locahost and every command sent to it is repeated to the remote host on the remote port.  

*Doesn't use Netcat*


#### station.py

Pre-version of a station class.