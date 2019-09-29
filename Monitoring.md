The iteration for printers contains several necessary steps
such as installing octoprint clients for 3D printers
(on RasperryPi).

Octoprint then allows you to control the different printers as well as
transmit the necessary informations to the monitoring (temp,
status, \....). The monitoring is then done with the help of Grafana and
printer information query client, Prometheus.

A RasperryPi will be required for the different octoprint clients (in
depending on the number of printers) and a server will be needed to
grafana and the various prometheus customers.

Installation of Octoprint
=========================

#### To install Octoprint:  
https://octoprint.org/download/

#### To install the different octoprint clients:  
http://thomas-messmer.com/index.php/14-free-knowledge/howtos/79-setting-up-octoprint-for-multiple-printers

Once installed, octoprint allows you to control the printers, but
it is then necessary to be able to transmit the information that we need

#### To install the prometheus plugin:
https://github.com/sbelectronics/octoprint-prometheus

The relevant information is then exported as
scrapable data by prometheus at the address: <http://0.0.0.0:8000>
(by default) it will then be necessary to install prometheus clients on the
server to provide the "parser" and treat them with grafana

To do this, it will be necessary to create as many prometheus customers as there are Octoprint customers.
In order to respond to maintenance concerns, we have
wanted to turn users into services so that they could
start when the server starts.

#### Webcam installation (ProTip):
Use: Udev, lsusb, udevadm