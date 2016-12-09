Welcome to the rara-onepay wiki!

//gitインストール
sudo yum install git -y

//composer インストール
curl -sS https://getcomposer.org/installer | sudo php
mv composer.phar /usr/local/bin/composer
sudo mv composer.phar /usr/local/bin/composer
sudo ln -s /usr/local/bin/composer /usr/bin/composer

//Documnet directry の作成と設定
mkdir /var/www/onepay
sudo vim /etc/httpd/conf/httpd.conf 
	Document root を/var/www/onepay/laravel/public
	AllowOverride None を　AllowOverride All　に変更
	
//apache 再起動
sudo apachectl restart


//composer install
cd /var/www/onepay/
git clone https://github.com/laravel/laravel.git
cd laravel
composer install

//envファイル作成
cp .env.example .env
vim .env
	URLとDBを設定

//権限設定
sudo chown -R apache.apache /var/www/onepay/laravel
sudo chmod -R 755 /var/www/onepay/laravel

//キー発行
cd laravel/
sudo chmod -R 777 /var/www/onepay/laravel/storage/logs/
sudo  php artisan key:generate

//完了
php artisan migrate 