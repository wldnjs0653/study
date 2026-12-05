# encoding: UTF-8
# 워커 VM을 2대 만든다. 마스터는 아래에서 별도로 1대 정의한다.
NodeCnt = 2

# Vagrantfile 설정 형식 버전 2를 사용한다.
Vagrant.configure("2") do |config|
    
  # VM의 기반 이미지. 로컬에 없으면 공식 Rocky Linux 8.8 VMware 박스를 받는다.
  config.vm.box = "rocky88-vmware"
  config.vm.box_url = "https://dl.rockylinux.org/vault/rocky/8.8/images/x86_64/Rocky-8-Vagrant-VMware-8.8-20230518.0.x86_64.box"
  # 다운로드한 파일이 공식 이미지와 일치하는지 SHA-256으로 확인한다.
  config.vm.box_download_checksum_type = "sha256"
  config.vm.box_download_checksum = "0ed55d918bdfae592d4dd575d2b3840d4eea58f0b01db0e191b11ea130e50bb3"

  # Disk 확장설정 추가
  # VM별 가상 디스크를 30GB로 지정한다. XFS 루트 파티션의 확장 조건은 아래 설치 스크립트에 있다.
  config.vm.disk :disk, name: "primary", size: "30GB", primary: true
  # VMware Workstation용 설정. 각 VM은 독립된 디스크 복제본을 사용한다.
  config.vm.provider "vmware_desktop" do |vmware|
    vmware.linked_clone = false
  end

  # 모든 VM에서 공통 설치 스크립트를 게스트의 root 권한으로 실행한다.
  config.vm.provision :shell, privileged: true, inline: $install_default

  # 마스터 VM 1대. Vagrant 명령에서 쓰는 이름과 Linux 호스트명은 각각 지정한다.
  config.vm.define "master-node" do |master|
    master.vm.hostname = "k8s-master"
    master.vm.network "private_network", ip: "192.168.56.30"
    # 마스터에 RAM 4096MB와 vCPU 4개를 할당한다.
    master.vm.provider "vmware_desktop" do |vmware|
      vmware.vmx["memsize"] = "4096"
      vmware.vmx["numvcpus"] = "4"
    end
    # 마스터에서만 클러스터 초기화 및 마스터 전용 설치를 실행한다.
    master.vm.provision :shell, privileged: true, inline: $install_master
  end

  # i가 1, 2일 때 worker-node1, worker-node2를 만들고 IP 끝자리를 31, 32로 지정한다.
  (1..NodeCnt).each do |i|
    config.vm.define "worker-node#{i}" do |node|
      node.vm.hostname = "k8s-worker#{i}"
      node.vm.network "private_network", ip: "192.168.56.#{i + 30}"
      # 각 워커에 RAM 3072MB와 vCPU 3개를 할당한다.
      node.vm.provider "vmware_desktop" do |vmware|
        vmware.vmx["memsize"] = "3072"
        vmware.vmx["numvcpus"] = "3"
        vmware.vmx["cpuid.corespersocket"] = "1"
      end
    end
  end
end

$install_default = <<-SHELL

echo '======== [4] Rocky Linux 기본 설정 ========'
echo '======== [4-1] 패키지 업데이트 ========'
# 강의와 동일한 실습 환경을 유지하기 위해 Linux Update 주석 처리
# yum -y update

# 초기 root 비밀번호 변경을 원하시면 아래 주석을 풀고 [새로운비밀번호]에 비번을 입력해주세요
# echo "root:새로운비밀번호" | chpasswd

echo '======== [4-2] 타임존 설정 및 동기화========'
timedatectl set-timezone Asia/Seoul
timedatectl set-ntp true
chronyc makestep

echo '======== [4-3] Disk 확장 / Bug: soft lockup 설정 추가========'
# https://cafe.naver.com/kubeops/25
root_device="$(findmnt -n -o SOURCE /)"
root_partition="$(basename "$(readlink -f "$root_device")")"
partition_info="/sys/class/block/$root_partition/partition"
if [ "$(findmnt -n -o FSTYPE /)" = xfs ] && [ -r "$partition_info" ]; then
  root_disk="$(lsblk -dn -o PKNAME "$root_device")"
  read -r partition_number < "$partition_info"
  if [ -n "$root_disk" ] && yum install -y cloud-utils-growpart; then
    growpart "/dev/$root_disk" "$partition_number"
    xfs_growfs /
  fi
else
  echo 'Skipping partition growth: root is not a directly mounted XFS partition.'
fi

echo '======== [4-4] [WARNING FileExisting-tc]: tc not found in system path 로그 관련 업데이트 ========'
yum install -y yum-utils iproute-tc

echo '======= [4-4] hosts 설정 =========='
cat << EOF >> /etc/hosts
192.168.56.30 k8s-master
192.168.56.31 k8s-worker1
192.168.56.32 k8s-worker2
EOF

echo '======== [5] kubeadm 설치 전 사전작업 ========'
echo '======== [5] 방화벽 해제 ========'
systemctl stop firewalld && systemctl disable firewalld

echo '======== [5] Swap 비활성화 ========'
swapoff -a && sed -i '/ swap / s/^/#/' /etc/fstab


echo '======== [6] 컨테이너 런타임 설치 ========'
echo '======== [6-1] 컨테이너 런타임 설치 전 사전작업 ========'
echo '======== [6-1] iptable 세팅 ========'
cat <<EOF |tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

cat <<EOF |tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system

echo '======== [6-2] 컨테이너 런타임 (containerd 설치) ========'
echo '======== [6-2-1] containerd 패키지 설치 (option2) ========'
echo '======== [6-2-1-1] docker engine 설치 ========'
echo '======== [6-2-1-1] repo 설정 ========'
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

echo '======== [6-2-1-1] containerd 설치 ========'
yum install -y containerd.io-1.6.21-3.1.el8
systemctl daemon-reload
systemctl enable --now containerd

echo '======== [6-3] 컨테이너 런타임 : cri 활성화 ========'
# defualt cgroupfs에서 systemd로 변경 (kubernetes default는 systemd)
containerd config default > /etc/containerd/config.toml
sed -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd



echo '======== [7] kubeadm 설치 ========'
echo '======== [7] repo 설정 ========'
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.27/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.27/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF


echo '======== [7] SELinux 설정 ========'
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

echo '======== [7] kubelet, kubeadm, kubectl 패키지 설치 ========'
yum install -y kubelet-1.27.2-150500.1.1.x86_64 kubeadm-1.27.2-150500.1.1.x86_64 kubectl-1.27.2-150500.1.1.x86_64 --disableexcludes=kubernetes
systemctl enable --now kubelet

SHELL


$install_master = <<-SHELL

echo '======== [8] kubeadm으로 클러스터 생성  ========'
echo '======== [8-1] 클러스터 초기화 (Pod Network 세팅) ========'
kubeadm init --pod-network-cidr=20.96.0.0/12 --apiserver-advertise-address 192.168.56.30

echo '======== [8-2] kubectl 사용 설정 ========'
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

echo '======== [8-3] Pod Network 설치 (calico) ========'
kubectl create -f https://raw.githubusercontent.com/k8s-1pro/install/main/ground/k8s-1.27/calico-3.26.4/calico.yaml
kubectl create -f https://raw.githubusercontent.com/k8s-1pro/install/main/ground/k8s-1.27/calico-3.26.4/calico-custom.yaml

echo '======== [8-4] Master에 Pod를 생성 할수 있도록 설정 ========'
kubectl taint nodes k8s-master node-role.kubernetes.io/control-plane-

echo '======== [9] 쿠버네티스 편의기능 설치 ========'
echo '======== [9-1] kubectl 자동완성 기능 ========'
echo "source <(kubectl completion bash)" >> ~/.bashrc
echo 'alias k=kubectl' >>~/.bashrc
echo 'complete -o default -F __start_kubectl k' >>~/.bashrc

echo '======== [9-2] Dashboard 설치 ========'
kubectl create -f https://raw.githubusercontent.com/k8s-1pro/install/main/ground/k8s-1.27/dashboard-2.7.0/dashboard.yaml

echo '======== [9-3] Metrics Server 설치 ========'
kubectl create -f https://raw.githubusercontent.com/k8s-1pro/install/main/ground/k8s-1.27/metrics-server-0.6.3/metrics-server.yaml
SHELL
