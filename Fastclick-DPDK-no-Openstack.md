##  Openstack

Será necessário uma configuração do openstack com **kvm** habilitado. Para isso, execute o comando `kvm-ok` que deve retornar o seguinte resultado:
```
INFO: /dev/kvm exists <br/>
KVM acceleration can be used
```

Feito isso, proceda para a etapa de instalação do openstack. Para habilitar a criação de máquinas virtuais com kvm no openstack será necessário editar o arquivo `/etc/nova/nova.conf`, que deve conter a seguinte configuração:
```
[libvirt]
cpu_mode = host-passthrough
virt_type = kvm
```

Numa instalação com o devstack, adicione as seguintes linhas ao `local.conf`:
```
##
#libvirt
##
VIRT_DRIVER=libvirt
# To use nested KVM, un-comment the below line
LIBVIRT_TYPE=kvm

[[post-config|/etc/nova/nova.conf]]
[libvirt]
cpu_mode = host-passthrough
```

Com o openstack instalado, acesse o horizon e crie uma imagem da distro que preferir com o seguinte metadado: `hw_vif_model e1000`. Para isso:
1.  Clique em **Projeto > Imagens > Criar Imagem > Metadado > libvirt Driver Options for Images > Virtual Network Interface**. 
2.  Selecione **e1000** em **hw_vif_model**. 
3.  Crie a imagem e crie uma VM com a imagem criada.

##  Máquina Virtual

Acesse a máquina virtual, em nosso caso estamos utilizando uma cloud image do ubuntu 16.04.5. Para isso, é necessário ter configurado no mínimo 3 redes (publica, tenant e management), e um roteador no Openstack. O acesso a uma VM no openstack se dá através dos namespaces do Linux, por exemplo: 
```
sudo ip netns exec qrouter-84c5e6ed-f48e-4c2e-a3b5-7076031ea835 ssh -i key.pem ubuntu@192.168.120.7
```
, onde q-router* é o id do roteador openstack, key.pem é a chave privada criada no openstack, e 192.168.120.7 é o endereço da VM na rede management.

### Instalando o DPDK

1.  Atualize a máquina e baixe os pacotes necessários: `apt update && apt install -y python libpcap-dev build-essential`
2.  [Baixe](http://fast.dpdk.org/rel/dpdk-16.11.8.tar.xz) o código do DPDK compatível com o Fastclick (<17.05)
3.  Descompacte o arquivo: `tar xfv dpdk-16.11.8.tar.xz` e renomeie a pasta descompactada para dpdk
4.  O dpdk precisa de duas variáveis de ambiente configuradas. Para isso, crie um arquivo com o seguinte conteúdo:
```
export RTE_SDK=$HOME/dpdk
export RTE_TARGET=x86_64-native-linuxapp-gcc
```
5.  Execute o comando **source** no arquivo para carregar as variáveis de ambiente.
6.  Dentro da pasta do dpdk há um assitente de instalação em **tools/dpdk-setup.sh**. Execute-o.
    *  Para compilar o dpdk execute o **item 13**
    *  Saia do assistente com o **item 33**, entre na pasta criada(x86_64-native-linuxapp-gcc) e execute o comando `make`
    *  Execute novamente o assistente e rode os itens: **16,17,18,20,21,22,23,24,27**

**OBS.: A máquina virtual deve conter duas interfaces de rede. Uma management e uma tenant que deve ficar sem IP para que o fastclick possa operar. Com isso, nos itens 22 e 23 indique a interface associada a rede tenant**

### Instalando o Fastclick

Com o dpdk instalado e configurado, é o omento de configurar o fastclick.
1.  [Baixe](https://gitlab.run.montefiore.ulg.ac.be/sdn-pp/fastclick) o fastclick
2.  Entre na pasta e execute-o com o dpdk: 
```
./configure --enable-multithread --disable-linuxmodule --enable-intel-cpu --enable-user-multithread --verbose CFLAGS="-g -O3" CXXFLAGS="-g -std=gnu++11 -O3" --disable-dynamic-linking --enable-poll --enable-bound-port-transfer --enable-dpdk --enable-batch --with-netmap=no --enable-zerocopy --enable-dpdk-pool --disable-dpdk-packet
```
3.  Crie o seu arquivo (.click) e execute: ```sudo bin/click --dpdk -- /caminho/para/arquivo.click```
    