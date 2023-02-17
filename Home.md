Deployment setup

OS Ubuntu
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y atop inetutils-ping vim git net-tools
# reboot: sudo shutdown -r now
# install go - eg for x86
curl -L https://go.dev/dl/go1.19.6.linux-amd64.tar.gz | (cd /usr/local; sudo tar xvfz -)
# or arm
curl -L https://go.dev/dl/go1.19.6.linux-arm64.tar.gz | (cd /usr/local; sudo tar xvfz -)
echo 'PATH=/usr/local/go/bin:$HOME/go/bin:$PATH' >> ~/.profile
. ~/.profile
go version # to check
git clone https://github.com/fortio/demo-deployment.git
cd demo-deployment
# may copy/share certs
sudo cp fortio.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable fortio
./update.sh
# also reboot to check it sticks/restarts
# check debug locally:
curl -v -H Host:debug.fortio.org localhost
# for oracle cloud - ports are blocked on ipv4
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save
# tailscale
curl -fsSL https://tailscale.com/install.sh | sh
# enable ssh
sudo tailscale up --ssh
# reboot to check it all sticks
sudo shutdown -r now
sudo systemctl status fortio
```
