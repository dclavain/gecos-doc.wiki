<a href="#instalando_el_servidor_gecos" id="instalando_el_servidor_gecos">Instalando el servidor GECOS</a>
==========================================================================================================

<a href="#opcion_2instalacion_como_maquina_fisica" id="opcion_2instalacion_como_maquina_fisica">Opción 2: Instalación como máquina física</a>
---------------------------------------------------------------------------------------------------------------------------------------------

Si esto es demasiado avanzado para usted, pruebe a <a href="./v1-instalacion_como_maquina_virtual" class="wikilink1" title="v1:instalacion_como_maquina_virtual">instalar el servidor GECOS como máquina virtual</a>.

Si en vez de usar la máquina virtual prefiere hacer la **instalación del servidor como máquina física** desde cero, puede seguir los siguientes pasos detallados.

El siguiente ejemplo instala un servidor GECOS en una distribución Red Hat Enterprise Linux. Proviene del fichero <a href="http://forja.guadalinex.org/svn/gecos/server/RHEL-install-guide" class="urlextern" title="http://forja.guadalinex.org/svn/gecos/server/RHEL-install-guide">RHEL-install-guide</a>, al que se le han traducido los comentarios e introducido otros para mejorar su legibilidad.

<a href="./v1-instalacion_como_maquina_fisica" class="mediafile mf_" title="Descargar trozo de código fuente">RHEL-install-guide</a>  
``` code
#!/bin/bash
 
# Variables que le servirán durante el proceso de instalación
DEPENDS="nginx httpd rubygem-chef-server java-1.6.0-openjdk git mod_ssl mod_auth_pam mod_php php-pecl-jsoni curl gcc ruby-devel sqlite openldap"
NODEJS_VER="0.6.5"
GEM_DEPENDS="bundler"
DB_PASSWD="gecos"
KITCHEN_ROOTDIR="/var/www"
export PATH=$PATH:/var/lib/gems/1.8/bin/
 
# Opcionalmente, desactive selinux para evitar posibles problemas
setsebool allow_httpd_mod_auth_pam 1
 
# Configurando repositorios
cat > /etc/yum.repos.d/nginx.repo <<EOF
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/rhel/5/$basearch/
gpgcheck=0
enabled=1
EOF
 
rpm -Uvh http://rbel.frameos.org/rbel5
rpm -Uvh http://dl.fedoraproject.org/pub/epel/5/i386/epel-release-5-4.noarch.rpm
 
# Instalando dependencias
yum install $DEPENDS
 
# Instalando Chef
setup-chef-server.sh
chown chef:apache /etc/chef/validation.pem
chmod 640 /etc/chef/validation.pem
 
# Configurando apache/nginx 
chkconfig --levels 235 httpd nginx on
 
# nginx
mkdir /etc/nginx/conf.d/disabled
mv /etc/nginx/conf.d/* /etc/nginx/conf.d/disabled
wget http://forja.guadalinex.org/svn/gecos/server/gecos-server-misc-config/nginx-conf/sites/gecos-server -O /etc/nginx/conf.d/gecos-server.conf
 
# apache
mkdir /etc/httpd/conf.d/disabled
mv /etc/httpd/conf.d/README /etc/httpd/conf.d/disabled
mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/disabled
mv /etc/httpd/conf.d/ssl.conf /etc/httpd/conf.d/disabled
 
wget http://forja.guadalinex.org/svn/gecos/server/gecos-server-misc-config/apache-conf/sites/gecos-server -O /etc/httpd/conf.d/gecos-server.conf
wget http://forja.guadalinex.org/svn/gecos/server/gecos-server-misc-config/apache-conf/sites/ports.conf-rhel -O /etc/httpd/conf.d/ports.conf
 
groupadd shadow
gpasswd -a apache shadow
chown root:shadow /etc/shadow 
chmod 440 /etc/shadow 
 
# Generando certificado SSL para servidor web con Chef ( http://wiki.opscode.com/display/chef/How+to+Proxy+Chef+Server+with+Apache#HowtoProxyChefServerwithApache-CreateSSLCertificate )
# Use gecos-server.local o el FQDN (de modo que la linea siguiente es opcional)
sed -i 's/127.0.0.1\t\t\(.*\)/127.0.0.1\tgecos-server.local \1/g' /etc/hosts
cd; git clone git://github.com/opscode/chef-repo.git; cd chef-repo
gem install rake
rake ssl_cert FQDN=gecos-server.local
mkdir -p /etc/chef/certificates
cp certificates/gecos-server.local.pem /etc/chef/certificates 
 
# Instalando herramientas especificas para GECOS
pecl install json
cd /var/www
svn co http://forja.guadalinex.org/svn/gecos/server/gecos-server-main-menu/
chown -R apache: gecos-server-main-menu
svn co http://forja.guadalinex.org/svn/gecos/server/autoconfig-editor/
chown -R apache: autconfig-editor
svn co http://forja.guadalinex.org/svn/gecos/server/tools/
chown -R apache: tools
 
# Instalando eXtplorer, el explorador de ficheros
wget http://extplorer.net/attachments/download/12/com_eXtplorer_2.1.0RC5.zip -O /tmp/extplorer.zip
mkdir /usr/share/extplorer
cd /usr/share/extplorer
unzip /tmp/extplorer.zip
svn export http://forja.guadalinex.org/svn/gecos/server/gecos-server-misc-config/extplorer-conf/config /usr/share/extplorer/config --force
tar zxf scripts.tar.gz
chown -R apache: *
mkdir -p /var/www/files/Public
chown -R apache: /var/www/files
 
# Descargando Kitchen, para la gestion del parque informatico
cd /var/wwW/
git clone http://github.com/gecos-team/kitchen.git
 
# Instalando nodejs a partir de los fuentes
cd /tmp
rm -rf node
git clone https://github.com/joyent/node.git
cd node
git checkout v"$NODEJS_VER"
 
./configure --prefix=/usr/local/share/node
make
make install
 
# Enlazando binarios con el path disponible en $PATH
for binary in /usr/local/share/node/bin/*
do
        ln -s $binary /usr/local/bin/
done
 
# Instalando Kitchen
cd $KITCHEN_ROOTDIR
rm -rf kitchen
git clone https://github.com/gecos-team/kitchen.git
cd kitchen
 
sed -i "s/\(.*username:.*\)/\1\n    password: $DB_PASSWORD/g" config/database.yml
 
sed -i "s|_KITCHEN_PATH_|$KITCHEN_ROOTDIR/kitchen|g" resources/kitchen.init.d
cp resources/kitchen.init.d /etc/init.d/kitchen
chmod +x /etc/init.d/kitchen
 
ln -s /etc/init.d/kitchen /etc/rc2.d/S99kitchen
ln -s /etc/init.d/kitchen /etc/rc2.d/K99kitchen
 
# Para RHEL5, instalar esta version de SQLite
mkdir tmp
cd tmp
wget http://www.sqlite.org/sqlite-autoconf-3071100.tar.gz
tar zxf sqlite-autoconf-3071100.tar.gz
cd sqlite-autoconf-3071100
./configure --prefix=/usr
make
make install
 
# Instalando gem_depends
gem install $GEM_DEPENDS
bundle install
 
# Preparando base de datos Kitchen
RAILS_ENV=production rake db:create
RAILS_ENV=production rake db:migrate
RAILS_ENV=production bundle exec rake assets:precompile
RAILS_ENV=production rake db:seed
 
# Descargando los backends de Kitchen para tener actualizada la lista de impresoras y repositorios
svn up http://forja.guadalinex.org/svn/gecos/server/backends
cp backends/kitchen-backends /etc/cron.d
 
# Instalando knife
cd /root
mkdir .chef
 
# Creando el cliente admin y subiendolo a couchdb
openssl genrsa -out chef-admin.pem 2048
openssl rsa -in chef-admin.pem -pubout -out chef-admin-pub.pem
 
cat > chef-admin.json <<EOF
{
    "admin": true,
    "chef_type": "client",
    "json_class": "Chef::ApiClient",
    "name": "chef-admin",
    "public_key": "$(cat chef-admin-pub.pem)"
}
EOF
 
curl -H "Content-Type: application/json" -X POST --data-binary @chef-admin.json http://localhost:5984/chef/
 
cat > knife.rb <<EOF
log_level                :info
log_location             STDOUT
node_name                'chef-admin'
client_key               '/root/.chef/chef-admin.pem'
validation_client_name   'chef-validator'
validation_key           '/etc/chef/validation.pem'
chef_server_url          'http://localhost:4000'
cache_type               'BasicFile'
cache_options( :path => '/root/.chef/checksums' )
EOF
 
# add kitchen's chef client cert with knife 
 
knife client create kitchen -n -y -a -f /var/www/kitchen/config/chef/kitchen.pem
 
# Descargando los recetarios y subiendolos
cd /root/chef-repo/cookbooks
git clone http://github.com/gecos-team/cookbook-usermanagement.git usermanagement
git clone http://github.com/gecos-team/cookbook-software_management.git software_management
git clone http://github.com/gecos-team/cookbook-workstation_management.git workstation_management
git clone http://github.com/gecos-team/cookbook-printers_management.git printers_management
git clone http://github.com/gecos-team/cookbook-ohai-gecos.git ohai-gecos
 
for cookbook in $(ls |grep -v README); do knife cookbook upload $cookbook; done
 
# Creando roles basicos de GECOS y configurandolos
knife role create default_group -n
knife role create users_managed -n
 
cat > /root/chef-repo/roles/default_group.json <<EOF
{
  "name": "default_group",
  "default_attributes": {
  },
  "json_class": "Chef::Role",
  "env_run_lists": {
  },
  "run_list": [ "recipe[ohai-gecos]", "recipe[usermanagement::base_groups]"
  ],
  "description": "",
  "chef_type": "role",
  "override_attributes": {
  }
}
EOF
 
cat > /root/chef-repo/roles/users_managed.json <<EOF
{
  "name": "users_managed",
  "default_attributes": {
  },
  "json_class": "Chef::Role",
  "env_run_lists": {
  }st": [
    "recipe[ohai-gecos]",
    "recipe[usermanagement::autostart]",
    "recipe[usermanagement::external_units]",
    "recipe[usermanagement::network_folders]",
    "recipe[usermanagement::proxy]",
    "recipe[usermanagement::resource_sharing]",
    "recipe[usermanagement::web_bookmarks]",
    "recipe[usermanagement::web_start_page]",
    "recipe[usermanagement::background]",
    "recipe[usermanagement::screensaver]",
    "recipe[usermanagement::launchers]"
  ],
  "description": "",
  "chef_type": "role",
  "override_attributes": {
  }
}
EOF
 
knife role from file chef-repo/roles/default_group.json
knife role from file chef-repo/roles/users_managed.json
 
# Creando databags basicos de GECOS y rellenandolos
knife data bag create users
knife data bag create sources_list
knife data bag create available_printers
knife data bag create printers
svn export http://forja.guadalinex.org/svn/gecos/server/gecos-server-misc-config/databags /tmp/databags
for json in $(find /tmp/databags/printers -name *.json); do knife data bag from file printers $json -n; done
for json in $(find /tmp/databags/sources_list -name *.json); do knife data bag from file sources_list $json -n; done
for json in $(find /tmp/databags/users -name *.json); do knife data bag from file users $json -n; done
 
# Reiniciando servicios
service httpd restart
service nginx restart
service kitchen start
```


