# setup-app-practice

## 概要

COACHTECH 2026年9月改訂版教材 Tutorial 9-1-7「環境構築ハンズオン」で作成した成果物です。
Laravel Sail と Docker を使って、Tutorial 9〜10 のハンズオンで使う開発環境を構築しました。

## 使用技術

- PHP 8.5.13
- Laravel 10.50.5
- Laravel Sail 1.70.0（Docker Compose）
- MySQL 8.4.11
- phpMyAdmin 5.2.3

## 学んだこと

- Laravel 10.x と Laravel Sail を使用して、開発環境を構築する方法
- エイリアスを使って、長いコマンドに短い別名をつける方法
- ブラウザでLaravelのウェルカム画面表示とphpMyAdminの画面表示の動作確認をする方法

## 動作確認

```bash
# Laravel 10.xプロジェクトを作成
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    composer create-project laravel/laravel:^10.0 setup-app-practice

# プロジェクトディレクトリに移動
cd setup-app-practice

# Laravel Sailのインストール
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    composer require laravel/sail --dev

# Sailの設定ファイルを生成
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    php artisan sail:install --with=mysql

```

### .envファイルの確認

以下はローカル開発環境用の初期設定値です。
本番環境では安全なパスワードを設定してください。

```dotenv
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=sail
DB_PASSWORD=password
```

### phpMyAdminの追加

compose.yamlのservices内に以下を追加します。

```yaml
    phpmyadmin:
        image: 'phpmyadmin:latest'
        ports:
            - '${FORWARD_PHPMYADMIN_PORT:-8080}:80'
        environment:
            PMA_HOST: mysql
            PMA_USER: '${DB_USERNAME}'
            PMA_PASSWORD: '${DB_PASSWORD}'
        networks:
            - sail
        depends_on:
            - mysql
```

### Sailの起動と初期設定

```bash

# Sailの起動
./vendor/bin/sail up -d

# エイリアスの設定（未設定の場合のみ実行）
echo "alias sail='[ -f sail ] && bash sail || bash vendor/bin/sail'" >> ~/.zshrc
exec $SHELL

# アプリケーションキーの生成
./vendor/bin/sail artisan key:generate
# または
sail artisan key:generate
```

## URL

- Laravel：http://localhost
- phpMyAdmin：http://localhost:8080
