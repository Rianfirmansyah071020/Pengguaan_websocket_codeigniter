# Dokumentasi penggunaan websocket pada codeigniter

untuk menggunakan websocket pada codeigniter bukanlah suatu yang mudah karena codeigniter secara default tidak menghandle untuk penggunaan websocket sehingga kita harus membuat custom sendiri dari awal, nah berikut yang dapat dilakukan untuk penggunaan websocket pada codeigniter

## # Install kebutuhan websocket yaitu

```bash
composer require cboden/ratchet react/event-loop
```

lalu tambahkan konfigurasi websocket pada composer.json

```json
"autoload": {
    "psr-4": {
      "App\\": "app/",
      "Config\\": "app/Config/",
      "WebSocket\\": "WebSocket/"
    },
    "exclude-from-classmap": [
      "**/Database/Migrations/**"
    ]
  },
```

dengan tujuan agar folder websoket dapat dijalankan dan dikenali oleh autoload

## # Contoh penggunaan websocket

![alt text](image.png)

diatas dapat dijadikan sebagai referensi, untuk struktur penggunaan websocket

lalu buat konfigurasi server pada file

```bash
WebSocket\server.php
```

dengan isi

```php
<?php
// websocket/server.php

require __DIR__ . '/../vendor/autoload.php';

use Ratchet\Http\HttpServer;
use Ratchet\WebSocket\WsServer;
use React\EventLoop\Loop;
use React\Socket\SocketServer;
use Ratchet\Server\IoServer;

use WebSocket\Handlers\AgamaHandler;
// use WebSocket\Handlers\JenisKelaminHandler;
// use WebSocket\Handlers\GelarDepanHandler;

$loop = Loop::get();

// AGAMA SERVER
$agamaServer = new HttpServer(new WsServer(new AgamaHandler($loop)));
$agamaSocket = new SocketServer('0.0.0.0:8081', [], $loop);
$agamaIo = new IoServer($agamaServer, $agamaSocket, $loop);
echo "✅ Agama WebSocket aktif di ws://localhost:8081\n";

// TAMBAH SERVER LAINNYA:
// jenis kelamin -> 8082, gelar depan -> 8083, dst

$loop->run();
```

lalu konfigurasi untuk melakukan pengecekan data ke database dan pengiriman data ke view dari server

```bash
WebSocket\Core\BaseHandler.php
```

isi dengan

```php
<?php

namespace WebSocket\Core;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;
use React\EventLoop\LoopInterface;

abstract class BaseHandler implements MessageComponentInterface
{
    protected $clients;
    protected $lastDataHash = '';

    public function __construct(LoopInterface $loop)
    {
        $this->clients = new \SplObjectStorage;
        $this->startDataWatcher($loop);
    }

    public function onOpen(ConnectionInterface $conn)
    {
        $this->clients->attach($conn);
        echo "New connection! ({$conn->resourceId})\n";
    }

    public function onClose(ConnectionInterface $conn)
    {
        $this->clients->detach($conn);
        echo "Connection {$conn->resourceId} closed\n";
    }

    public function onError(ConnectionInterface $conn, \Exception $e)
    {
        echo "Error: {$e->getMessage()}\n";
        $conn->close();
    }

    public function onMessage(ConnectionInterface $from, $msg)
    {
        $from->send(json_encode([
            'type' => $this->getType(),
            'data' => $this->getData(),
            'timestamp' => date('Y-m-d H:i:s')
        ]));
    }

    private function startDataWatcher(LoopInterface $loop)
    {
        $loop->addPeriodicTimer(3, function () {
            try {
                $newData = $this->getData();
                $newHash = md5(json_encode($newData));

                if ($newHash !== $this->lastDataHash) {
                    echo "Perubahan pada {$this->getType()} terdeteksi...\n";
                    $this->lastDataHash = $newHash;

                    $payload = json_encode([
                        'type' => $this->getType(),
                        'data' => $newData,
                        'timestamp' => date('Y-m-d H:i:s')
                    ], JSON_UNESCAPED_UNICODE);

                    foreach ($this->clients as $client) {
                        $client->send($payload);
                    }
                }
            } catch (\Exception $e) {
                echo "Watcher Error: {$e->getMessage()}\n";
            }
        });
    }

    // HARUS diimplementasi oleh subclass
    abstract protected function getData();
    abstract protected function getType();
}
```

lalu konfigurasi database

```bash
WebSocket\Core\DatabaseHelper.php
```

isi dengan

```php
<?php

namespace WebSocket\Core;

class DatabaseHelper
{
    public static function getConnection()
    {
        $mysqli = new \mysqli("localhost", "root", "", "inventory_v2", 3306);
        if ($mysqli->connect_error) {
            throw new \Exception("Koneksi gagal: " . $mysqli->connect_error);
        }
        return $mysqli;
    }

    public static function fetchData($query)
    {
        $conn = self::getConnection();
        $result = $conn->query($query);
        if (!$result) {
            throw new \Exception("Query gagal: " . $conn->error);
        }
        $data = $result->fetch_all(MYSQLI_ASSOC);
        $conn->close();
        return $data;
    }
}
```

lalu atur data yang di get ke database dan tabel tertentu

```bash
WebSocket\Handlers\AgamaHandler.php
```

isi dengan

```php
<?php

namespace WebSocket\Handlers;

use WebSocket\Core\BaseHandler;
use WebSocket\Core\DatabaseHelper;

class AgamaHandler extends BaseHandler
{
    protected function getData()
    {
        return DatabaseHelper::fetchData("SELECT * FROM agama WHERE status_agama = 1 ORDER BY updated_at DESC");
    }

    protected function getType()
    {
        return 'agama';
    }
}
```
