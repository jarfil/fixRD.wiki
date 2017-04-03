# Recipe 01

```bash
docker run -it --name fixrd debian:testing

apt-get update
apt-get install python-pip
pip install Pillow
pip install requests
cd /root/
apt-get install git
#git clone https://github.com/hithroc/fixRD.git
git clone https://github.com/ReneZeidler/fixRD.git
cd fixRD/
python ./img.py USERNAME PASSWORD

docker start fixrd

docker exec -it fixrd python /root/fixRD/img.py USERNAME1 PASSWORD1
docker exec -it fixrd python /root/fixRD/img.py USERNAME2 PASSWORD2
docker exec -it fixrd python /root/fixRD/img.py USERNAME3 PASSWORD3
...
```