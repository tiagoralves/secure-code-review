# 🏗️ Problemas Estruturais

## Visão Geral

Este documento identifica problemas estruturais, arquiteturais e de design da aplicação WDSAPP que contribuem para vulnerabilidades de segurança e dificultam a manutenção.

---

## 1. Arquitetura e Organização de Código

### 1.1 Ausência de Arquitetura em Camadas

**Problema:**
- Código mistura lógica de negócio, acesso a dados e apresentação
- Violação do princípio Single Responsibility
- Dificulta testes e manutenção

**Exemplo:**
```php
// Tudo em um único arquivo
<?php
$conn = mysqli_connect("localhost", "root", "");
$user = $_POST['username'];
$sql = "SELECT * FROM users WHERE username = '$user'";
echo "<h1>Bem-vindo, " . $user . "</h1>";
?>
```

**Impacto:**
- Dificulta identificação de vulnerabilidades
- Código não reutilizável
- Testes unitários impossíveis
- Manutenção custosa

**Solução Recomendada:**
```
src/
├── Controllers/     # Lógica de controle
├── Models/          # Acesso a dados
├── Views/           # Apresentação
├── Services/        # Lógica de negócio
└── Middleware/      # Validação, autenticação
```

---

### 1.2 Falta de Padrão MVC

**Problema:**
- Arquivos PHP monolíticos
- Lógica de negócio espalhada
- Impossível aplicar middleware de segurança

**Exemplo Atual:**
```php
// login.php - tudo junto
<?php
session_start();
$conn = mysqli_connect(...);
$username = $_POST['username'];
// SQL direto
// HTML direto
?>
```

**Solução com MVC:**
```php
// Controller
class AuthController {
    public function login(Request $request) {
        $validated = $request->validate([
            'username' => 'required|string',
            'password' => 'required|string'
        ]);
        
        return $this->authService->authenticate($validated);
    }
}
```

---

## 2. Gerenciamento de Configurações

### 2.1 Credenciais Hardcoded

**Problema:**
```php
$conn = mysqli_connect("localhost", "root", "senha123", "database");
```

**Impacto:**
- Exposição de credenciais no código-fonte
- Dificuldade em ambientes diferentes (dev, staging, prod)
- Risco de commit acidental de credenciais

**Solução:**
```php
// .env
DB_HOST=localhost
DB_USER=app_user
DB_PASS=complex_password_here
DB_NAME=production_db

// config.php
$config = [
    'db' => [
        'host' => getenv('DB_HOST'),
        'user' => getenv('DB_USER'),
        'pass' => getenv('DB_PASS'),
        'name' => getenv('DB_NAME')
    ]
];
```

---

### 2.2 Ausência de Configuração por Ambiente

**Problema:**
- Mesmas configurações para dev e produção
- Debug habilitado em produção
- Logs verbosos expondo informações sensíveis

**Exemplo do Problema:**
```php
error_reporting(E_ALL);
ini_set('display_errors', 1);
```

**Solução:**
```php
// config/app.php
return [
    'debug' => getenv('APP_DEBUG', false),
    'env' => getenv('APP_ENV', 'production'),
    'log_level' => getenv('LOG_LEVEL', 'error')
];

// Em produção: APP_DEBUG=false
// Em dev: APP_DEBUG=true
```

---

## 3. Gerenciamento de Dependências

### 3.1 Ausência de Composer

**Problema:**
- Bibliotecas incluídas manualmente
- Versões desatualizadas de dependências
- Sem controle de vulnerabilidades conhecidas

**Impacto:**
- Impossível usar ferramentas modernas de segurança
- Bibliotecas vulneráveis não identificadas
- Dificuldade em atualizar dependências

**Solução:**
```json
{
    "require": {
        "php": "^8.1",
        "vlucas/phpdotenv": "^5.5",
        "monolog/monolog": "^3.0"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0",
        "squizlabs/php_codesniffer": "^3.7"
    }
}
```

---

### 3.2 Falta de Autoloading

**Problema:**
```php
require_once 'includes/functions.php';
require_once 'includes/database.php';
require_once 'includes/auth.php';
// ... dezenas de requires
```

**Solução com PSR-4:**
```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

```php
// Uso automático
use App\Services\AuthService;
$auth = new AuthService();
```

---

## 4. Validação e Sanitização

### 4.1 Validação Inconsistente

**Problema:**
- Validação feita em alguns lugares, ignorada em outros
- Lógica de validação duplicada
- Validação apenas no frontend (bypassável)

**Exemplo:**
```php
// Arquivo 1: valida
if (strlen($username) > 50) die();

// Arquivo 2: não valida
$username = $_POST['username'];

// Arquivo 3: validação diferente
if (!preg_match('/^[a-z]+$/', $username)) die();
```

**Solução Centralizada:**
```php
class Validator {
    private $rules = [
        'username' => ['required', 'string', 'min:3', 'max:50', 'alpha_dash'],
        'email' => ['required', 'email', 'unique:users'],
        'password' => ['required', 'min:8', 'confirmed']
    ];
    
    public function validate($data, $rules) {
        // Lógica centralizada
    }
}
```

---

### 4.2 Falta de Input Sanitization Layer

**Problema:**
- Sanitização manual em cada endpoint
- Inconsistências e esquecimentos
- Código repetitivo

**Solução com Middleware:**
```php
class SanitizeInput {
    public function handle($request, $next) {
        // Sanitiza TODOS os inputs automaticamente
        $sanitized = array_map(function($value) {
            return is_string($value) 
                ? htmlspecialchars($value, ENT_QUOTES, 'UTF-8')
                : $value;
        }, $request->all());
        
        $request->merge($sanitized);
        return $next($request);
    }
}
```

---

## 5. Autenticação e Sessões

### 5.1 Gerenciamento de Sessão Inseguro

**Problema:**
```php
session_start(); // Configuração default insegura
$_SESSION['user_id'] = $id;
$_SESSION['is_admin'] = true; // Facilmente manipulável
```

**Riscos:**
- Session fixation
- Session hijacking
- Falta de regeneração de session ID
- Cookies sem flags de segurança

**Solução:**
```php
// Configuração segura
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1);
ini_set('session.cookie_samesite', 'Strict');
ini_set('session.use_strict_mode', 1);

session_start();
session_regenerate_id(true); // Regenerar após login

// Usar token CSRF
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));
```

---

### 5.2 Senhas Armazenadas Inseguramente

**Problema:**
```php
// MD5 ou SHA1 - NUNCA USAR!
$password = md5($_POST['password']);
$password = sha1($_POST['password']);

// Ou pior: plaintext
INSERT INTO users (password) VALUES ('$password')
```

**Solução:**
```php
// Hashing adequado
$hashed = password_hash($password, PASSWORD_ARGON2ID, [
    'memory_cost' => 65536,
    'time_cost' => 4,
    'threads' => 3
]);

// Verificação
if (password_verify($input_password, $stored_hash)) {
    // Login bem-sucedido
    
    // Rehash se necessário (algoritmo atualizado)
    if (password_needs_rehash($stored_hash, PASSWORD_ARGON2ID)) {
        $new_hash = password_hash($input_password, PASSWORD_ARGON2ID);
        // Atualizar no banco
    }
}
```

---

## 6. Tratamento de Erros

### 6.1 Mensagens de Erro Verbosas

**Problema:**
```php
or die("Erro: " . mysqli_error($conn));
// Expõe estrutura do banco, nomes de tabelas, etc.
```

**Exemplo de Output:**
```
Erro: Table 'database.usersss' doesn't exist
```

**Solução:**
```php
// Desenvolvimento
if (APP_ENV === 'development') {
    error_reporting(E_ALL);
    ini_set('display_errors', 1);
}

// Produção
if (APP_ENV === 'production') {
    error_reporting(0);
    ini_set('display_errors', 0);
    ini_set('log_errors', 1);
    ini_set('error_log', '/var/log/php/errors.log');
}

// Mensagens genéricas
try {
    // código
} catch (Exception $e) {
    Log::error($e->getMessage(), ['trace' => $e->getTrace()]);
    return response('Ocorreu um erro. Por favor, tente novamente.', 500);
}
```

---

### 6.2 Ausência de Logging Estruturado

**Problema:**
- Sem logs de segurança
- Impossível rastrear ataques
- Debugging difícil em produção

**Solução:**
```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\RotatingFileHandler;

$log = new Logger('security');
$log->pushHandler(new RotatingFileHandler('logs/security.log', 30, Logger::WARNING));

// Logging de eventos de segurança
$log->warning('Failed login attempt', [
    'username' => $username,
    'ip' => $_SERVER['REMOTE_ADDR'],
    'user_agent' => $_SERVER['HTTP_USER_AGENT'],
    'timestamp' => time()
]);
```

---

## 7. Banco de Dados

### 7.1 Uso de MySQLi Procedural

**Problema:**
```php
$conn = mysqli_connect("localhost", "user", "pass", "db");
$result = mysqli_query($conn, $sql);
while ($row = mysqli_fetch_assoc($result)) {
    // ...
}
```

**Limitações:**
- Verboso e repetitivo
- Propenso a erros
- Difícil de testar
- Sem abstração de banco

**Solução com PDO:**
```php
class Database {
    private $pdo;
    
    public function __construct() {
        $dsn = "mysql:host={$host};dbname={$db};charset=utf8mb4";
        $options = [
            PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES => false
        ];
        $this->pdo = new PDO($dsn, $user, $pass, $options);
    }
    
    public function query($sql, $params = []) {
        $stmt = $this->pdo->prepare($sql);
        $stmt->execute($params);
        return $stmt;
    }
}
```

---

### 7.2 Ausência de Migrations

**Problema:**
- Estrutura do banco não versionada
- Impossível replicar ambiente
- Deploy manual e propenso a erros

**Solução:**
```php
// migrations/001_create_users_table.php
class CreateUsersTable {
    public function up() {
        return "
            CREATE TABLE users (
                id INT AUTO_INCREMENT PRIMARY KEY,
                username VARCHAR(50) UNIQUE NOT NULL,
                email VARCHAR(255) UNIQUE NOT NULL,
                password_hash VARCHAR(255) NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
                INDEX idx_username (username),
                INDEX idx_email (email)
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
        ";
    }
    
    public function down() {
        return "DROP TABLE IF EXISTS users";
    }
}
```

---

## 8. Testes

### 8.1 Ausência Completa de Testes

**Problema:**
- Sem testes unitários
- Sem testes de integração
- Sem testes de segurança automatizados

**Impacto:**
- Regressões não detectadas
- Refatoração arriscada
- Correções de bugs geram novos bugs

**Solução:**
```php
// tests/Unit/AuthServiceTest.php
use PHPUnit\Framework\TestCase;

class AuthServiceTest extends TestCase {
    public function testLoginWithValidCredentials() {
        $auth = new AuthService();
        $result = $auth->login('admin', 'correct_password');
        $this->assertTrue($result);
    }
    
    public function testLoginWithInvalidCredentials() {
        $auth = new AuthService();
        $result = $auth->login('admin', 'wrong_password');
        $this->assertFalse($result);
    }
    
    public function testSQLInjectionPrevention() {
        $auth = new AuthService();
        $malicious = "admin' OR '1'='1";
        $result = $auth->login($malicious, 'any');
        $this->assertFalse($result);
    }
}
```

---

## 9. Segurança de Headers HTTP

### 9.1 Headers de Segurança Ausentes

**Problema:**
Aplicação não envia headers de segurança essenciais.

**Headers Faltando:**
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- Referrer-Policy

**Solução:**
```php
// Middleware de segurança
class SecurityHeaders {
    public function handle($request, $next) {
        $response = $next($request);
        
        $response->headers->set('X-Frame-Options', 'DENY');
        $response->headers->set('X-Content-Type-Options', 'nosniff');
        $response->headers->set('X-XSS-Protection', '1; mode=block');
        $response->headers->set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
        $response->headers->set('Content-Security-Policy', "default-src 'self'");
        $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
        
        return $response;
    }
}
```

---

## 10. Controle de Acesso

### 10.1 Falta de RBAC (Role-Based Access Control)

**Problema:**
```php
if ($_SESSION['user_id'] == 1) {
    // admin
} else {
    // user
}
```

**Limitações:**
- Controle binário (admin/user)
- Não escalável
- Difícil adicionar novos perfis
- Lógica espalhada

**Solução:**
```php
class Permission {
    private $roles = [
        'admin' => ['users.create', 'users.delete', 'posts.delete'],
        'editor' => ['posts.create', 'posts.edit', 'posts.delete'],
        'user' => ['posts.create', 'posts.edit_own']
    ];
    
    public function can($user, $permission) {
        $userPermissions = $this->roles[$user->role] ?? [];
        return in_array($permission, $userPermissions);
    }
}

// Uso
if (!$permission->can($user, 'users.delete')) {
    abort(403, 'Unauthorized');
}
```

---

## 11. Rate Limiting

### 11.1 Ausência de Rate Limiting

**Problema:**
- Sem proteção contra brute force
- Sem proteção contra DoS
- API endpoints sem throttling

**Impacto:**
- Tentativas ilimitadas de login
- Possibilidade de enumerar usuários
- Consumo excessivo de recursos

**Solução:**
```php
class RateLimiter {
    private $redis;
    
    public function attempt($key, $maxAttempts = 5, $decayMinutes = 1) {
        $attempts = $this->redis->get($key) ?? 0;
        
        if ($attempts >= $maxAttempts) {
            $ttl = $this->redis->ttl($key);
            throw new TooManyAttemptsException("Tente novamente em {$ttl} segundos");
        }
        
        $this->redis->incr($key);
        $this->redis->expire($key, $decayMinutes * 60);
    }
}

// Uso
$limiter->attempt('login:' . $ip, 5, 15); // 5 tentativas a cada 15 min
```

---

## 12. CSRF Protection

### 12.1 Ausência de Tokens CSRF

**Problema:**
Formulários não protegidos contra Cross-Site Request Forgery.

**Solução:**
```php
// Gerar token
function generateCSRFToken() {
    if (!isset($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

// Em formulários
<input type="hidden" name="csrf_token" value="<?= generateCSRFToken() ?>">

// Validar
function validateCSRFToken($token) {
    return isset($_SESSION['csrf_token']) 
        && hash_equals($_SESSION['csrf_token'], $token);
}

if (!validateCSRFToken($_POST['csrf_token'])) {
    die('CSRF token inválido');
}
```

---

## Resumo de Prioridades

### 🔴 Crítico (Implementar Imediatamente)
1. Separação em camadas (MVC)
2. Uso de Prepared Statements em TODOS os lugares
3. Configuração segura de sessões
4. Headers de segurança
5. CSRF protection

### 🟠 Alto (Implementar em 1-2 semanas)
1. Sistema de logging estruturado
2. Gerenciamento de configurações (.env)
3. Rate limiting
4. RBAC básico
5. Validação centralizada

### 🟡 Médio (Implementar em 1 mês)
1. Migrations de banco de dados
2. Testes automatizados
3. Composer e autoloading
4. Monitoramento e alertas

---

**Última atualização:** 2025-02-23  
**Responsável:** Tiago Alves  
**Versão do documento:** 1.0
