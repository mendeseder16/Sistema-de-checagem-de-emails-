# Estrutura do Projeto

1. Configuração do ambiente
2. Criação de um cliente HTTP
3. Definição dos testes

# Exemplo de Código

1. Instalação do PHPUnit

Se você ainda não tem o PHPUnit instalado, pode fazê-lo via composer:

```bash
composer require --dev phpunit/phpunit
```

2. Cliente HTTP (Guzzle)

Instale o Guzzle, caso necessário:

```bash
composer require guzzlehttp/guzzle
```

3. Exemplo de Código de Teste

Crie um arquivo chamado `EmailCheckApiTest.php`:

```php
<?php

use GuzzleHttp\Client;
use PHPUnit\Framework\TestCase;

class EmailCheckApiTest extends TestCase
{
    protected $client;
    protected $apiUrl = 'https://api.exemplo.com/check-email'; // Substitua pela URL da API

    protected function setUp(): void
    {
        $this->client = new Client();
    }

    public function testValidEmail()
    {
        $response = $this->client->request('POST', $this->apiUrl, [
            'json' => ['email' => 'teste@exemplo.com']
        ]);

        $this->assertEquals(200, $response->getStatusCode());
        $data = json_decode($response->getBody(), true);
        $this->assertTrue($data['valid']);
    }

    public function testInvalidEmail()
    {
        $response = $this->client->request('POST', $this->apiUrl, [
            'json' => ['email' => 'teste@invalid.com']
        ]);

        $this->assertEquals(200, $response->getStatusCode());
        $data = json_decode($response->getBody(), true);
        $this->assertFalse($data['valid']);
    }

    public function testEmptyEmail()
    {
        $response = $this->client->request('POST', $this->apiUrl, [
            'json' => ['email' => '']
        ]);

        $this->assertEquals(400, $response->getStatusCode());
        $data = json_decode($response->getBody(), true);
        $this->assertEquals('Email cannot be empty', $data['error']);
    }
}
```

# Explicação do Código

- setUp(): Método que é executado antes de cada teste, nesse caso, inicializa o cliente HTTP.
- testValidEmail(): Testa um e-mail válido, espera que a API retorne um status 200 e uma resposta que indica que o email é válido.
- testInvalidEmail(): Testa um e-mail inválido, espera que a API retorne um status 200 e uma resposta que indica que o email não é válido.
- testEmptyEmail(): Testa o envio de um e-mail vazio, espera retornar um status 400 e uma mensagem de erro apropriada.

# Execução dos Testes

Para executar os testes, você pode usar o seguinte comando no terminal:

```bash
./vendor/bin/phpunit EmailCheckApiTest.php
```

# Considerações Finais

- Certifique-se de que a API está em execução e acessível durante os testes.
