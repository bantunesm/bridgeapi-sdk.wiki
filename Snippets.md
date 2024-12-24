## Laravel/Acorn TestBridgeAPI command

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Intervalle\BridgeSDK\BridgeConfig;
use Intervalle\BridgeSDK\BridgeClient;

class TestBridgeAPI extends Command
{
    protected $signature = 'bridge:test';
    protected $description = 'Test de l\'intégration BridgeAPI';

    public function handle()
    {
        $this->info('🛠️ Début du test BridgeAPI...');

        try {
            $config = new BridgeConfig(
                env('BRIDGE_CLIENT_ID'),
                env('BRIDGE_CLIENT_SECRET')
            );

            $client = new BridgeClient($config);

            // Création d'un utilisateur
            $userUuid = $client->users()->createUser('test_user_' . time());
            $this->info("✅ Utilisateur créé avec UUID : $userUuid");

            // Authentification
            $userToken = $client->auth()->getUserToken($userUuid);
            $this->info("✅ Token utilisateur : $userToken");

            // Création d'une session
            $connectUrl = $client->connectSession()->createSession($userToken, 'testuser@example.com');
            $this->info("✅ Lien de connexion : $connectUrl");

            $this->info('🎯 Test BridgeAPI réussi !');
        } catch (\Throwable $e) {
            $this->error("❌ Erreur BridgeAPI : " . $e->getMessage());
        }
    }
}
```
