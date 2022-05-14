1. Use Raspberry image app. Enable SSH user robotlab, hostname epi etc.
2. Write to disk
3. Boot raspberry
4. ssh robotlab@epi.local
5. Create a wireless hotspot. https://www.diyhobi.com/setup-a-wireless-access-point-on-raspberry-pi-4-os-lite/
sudo nano /etc/dhcpcd.conf
Add
interface wlan0
static ip_address=192.168.4.1/24
nohook wpa_supplicant

sudo apt-get install hostapd

sudo service hostapd stop

interface=wlan0
ssid=RPI4
wpa_passphrase=12345678901
hw_mode=g
ieee80211n=1
channel=6
wmm_enabled=1
ignore_broadcast_ssid=0
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP

sudo nano /etc/default/hostapd

DAEMON_CONF="/etc/hostapd/hostapd.conf"
sudo systemctl unmask hostapd
sudo systemctl enable hostapd

sudo nano /etc/sysctl.conf

net.ipv4.ip_forward=1

sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"


sudo apt install dnsmasq
systemctl stop dnsmasq

sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
sudo nano /etc/dnsmasq.conf

sudo apt-get install iptables


sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT

sudo iptables -L -n -v
sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"

sudo nano /etc/rc.local

iptables-restore < /etc/iptables.ipv4.nat

systemctl enable dnsmasq
systemctl start dnsmasq
systemctl status dnsmasq

sudo reboot