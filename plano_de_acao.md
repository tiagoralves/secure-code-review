# 📋 Plano de Ação - Correção de Vulnerabilidades e Melhorias Estruturais

## 🎯 Objetivo

Transformar a aplicação WDSAPP de um baseline vulnerável (v0.1) em uma aplicação segura e bem estruturada (v1.0), seguindo as melhores práticas de segurança e desenvolvimento PHP moderno.

---

## 📊 Visão Geral

**Status Atual:**
- ✅ Fase de Análise: 100% completa
- 🔄 Fase de Correção: 10% completa (1/10 vulnerabilidades)
- ⏳ Fase de Implementação Estrutural: 0%
- ⏳ Fase de Testes: 0%

**Timeline Estimado:** 8-12 semanas  
**Última Atualização:** 2025-02-23

---

## 🗓️ Roadmap por Fases

### Fase 1: Correções Críticas de Segurança (Semanas 1-2) 🔴

**Objetivo:** Eliminar vulnerabilidades críticas que permitem comprometimento total do sistema.

#### Sprint 1.1 - Vulnerabilidades de Injeção (Semana 1)
**Prioridade:** 🔴 CRÍTICO

**Tasks:**

- [ ] **1.1.1 - Remover Backdoor**
  - Deletar arquivo `vulnerable/backdoor.php`
  - Verificar todos os arquivos por código suspeito similar
  - Implementar WAF rule para bloquear padrões de backdoor
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 1
  - **Esforço:** 2 horas

- [ ] **1.1.2 - Corrigir SQL Injection (Autenticação)**
  - Converter para Prepared Statements no `login.php`
  - Implementar hashing de senha com `password_hash()`
  - Adicionar validação de input
  - Criar testes unitários
  - **Responsável:** Tiago Alves
  - **Prazo:** Dias 1-2
  - **Esforço:** 6 horas

- [ ] **1.1.3 - Corrigir SQL Injection (Clientes)**
  - Converter `clients.php` para Prepared Statements
  - Implementar validação de tipo de dados
  - Adicionar sanitização de output
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 2
  - **Esforço:** 4 horas

- [ ] **1.1.4 - Corrigir XXE Injection**
  - Desabilitar external entities no parser XML
  - Implementar validação de XML schema
  - Limitar tamanho de upload XML
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 3
  - **Esforço:** 4 horas

**Entregáveis:**
- ✅ Código corrigido commitado
- ✅ Testes de segurança passando
- ✅ Documentação atualizada

**Critérios de Aceitação:**
- [ ] Scanner de vulnerabilidades não detecta SQL Injection
- [ ] Teste manual com payloads conhecidos falha
- [ ] Testes automatizados incluindo casos de ataque

---

#### Sprint 1.2 - Command Injection e Path Traversal (Semana 2)
**Prioridade:** 🔴 CRÍTICO

**Tasks:**

- [ ] **1.2.1 - Corrigir Path Traversal**
  - Implementar whitelist de diretórios
  - Usar `realpath()` e `basename()`
  - Validar extensões de arquivo permitidas
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 1-2
  - **Esforço:** 5 horas

- [ ] **1.2.2 - Corrigir Command Injection**
  - Substituir `system()` por funções PHP nativas
  - Implementar validação rígida de nomes de arquivo
  - Usar escapamento adequado se comando for necessário
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 2-3
  - **Esforço:** 5 horas

- [ ] **1.2.3 - Remover phpinfo() Público**
  - Deletar `info.php` da produção
  - Mover para área administrativa com autenticação
  - Implementar logging de acesso
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 3
  - **Esforço:** 2 horas

**Entregáveis:**
- ✅ Vulnerabilidades de alto risco eliminadas
- ✅ Code review completo
- ✅ Deploy em ambiente de staging

**Critérios de Aceitação:**
- [ ] Nenhuma vulnerabilidade crítica em scanners
- [ ] Penetration testing manual bem-sucedido
- [ ] Logs de segurança funcionando

---

### Fase 2: Vulnerabilidades de Média Prioridade (Semana 3) 🟠

#### Sprint 2.1 - XSS e Open Redirect

**Tasks:**

- [x] **2.1.1 - Corrigir XSS em Formulários** ✅
  - Status: CONCLUÍDO
  - Implementado `htmlspecialchars()` em todos os outputs
  - Validação de input adicionada

- [ ] **2.1.2 - Corrigir Open Redirect**
  - Implementar whitelist de domínios permitidos
  - Validar URLs com `parse_url()`
  - Adicionar logging de tentativas suspeitas
  - **Responsável:** Tiago Alves
  - **Prazo:** Dias 1-2
  - **Esforço:** 4 horas

- [ ] **2.1.3 - Implementar CSP Headers**
  - Configurar Content-Security-Policy
  - Testar em todos os navegadores
  - Ajustar política conforme necessário
  - **Responsável:** Tiago Alves
  - **Prazo:** Dia 3
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ Proteção contra XSS em toda aplicação
- ✅ Open Redirect bloqueado
- ✅ CSP implementado e testado

---

### Fase 3: Reestruturação Arquitetural (Semanas 4-6) 🏗️

#### Sprint 3.1 - Setup de Ambiente Moderno (Semana 4)

**Tasks:**

- [ ] **3.1.1 - Configurar Composer**
  - Criar `composer.json`
  - Instalar dependências essenciais
  - Configurar autoloading PSR-4
  - **Prazo:** Dia 1
  - **Esforço:** 3 horas

```json
{
  "require": {
    "php": "^8.1",
    "vlucas/phpdotenv": "^5.5",
    "monolog/monolog": "^3.5",
    "symfony/http-foundation": "^6.4"
  },
  "require-dev": {
    "phpunit/phpunit": "^10.5",
    "phpstan/phpstan": "^1.10",
    "squizlabs/php_codesniffer": "^3.8"
  },
  "autoload": {
    "psr-4": {
      "App\\": "src/"
    }
  }
}
```

- [ ] **3.1.2 - Configurar Gerenciamento de Ambiente**
  - Criar `.env.example`
  - Implementar carregamento de variáveis
  - Separar configs dev/staging/prod
  - **Prazo:** Dia 1-2
  - **Esforço:** 4 horas

- [ ] **3.1.3 - Estrutura de Diretórios**
  - Criar estrutura MVC
  - Organizar arquivos existentes
  - Configurar autoloading
  - **Prazo:** Dia 2-3
  - **Esforço:** 6 horas

```
project/
├── config/
│   ├── app.php
│   ├── database.php
│   └── security.php
├── src/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   ├── Middleware/
│   └── Validators/
├── public/
│   └── index.php
├── tests/
│   ├── Unit/
│   └── Integration/
├── logs/
├── .env.example
└── composer.json
```

**Entregáveis:**
- ✅ Composer configurado
- ✅ Autoloading funcionando
- ✅ Estrutura de diretórios moderna

---

#### Sprint 3.2 - Implementação MVC (Semana 5)

**Tasks:**

- [ ] **3.2.1 - Criar Camada de Roteamento**
  - Implementar router básico
  - Mapear rotas existentes
  - Adicionar middleware support
  - **Prazo:** Dias 1-2
  - **Esforço:** 8 horas

- [ ] **3.2.2 - Refatorar para Controllers**
  - Criar AuthController
  - Criar UserController
  - Migrar lógica dos arquivos monolíticos
  - **Prazo:** Dias 2-4
  - **Esforço:** 12 horas

- [ ] **3.2.3 - Implementar Models**
  - Criar User Model
  - Criar Client Model
  - Implementar Repository Pattern
  - **Prazo:** Dias 4-5
  - **Esforço:** 10 horas

**Exemplo de Controller:**
```php
namespace App\Controllers;

class AuthController extends BaseController {
    private AuthService $authService;
    
    public function __construct(AuthService $authService) {
        $this->authService = $authService;
    }
    
    public function login(Request $request) {
        $validated = $request->validate([
            'username' => 'required|string|max:50',
            'password' => 'required|string'
        ]);
        
        try {
            $user = $this->authService->authenticate(
                $validated['username'],
                $validated['password']
            );
            
            return $this->success(['user' => $user]);
        } catch (AuthenticationException $e) {
            return $this->error('Credenciais inválidas', 401);
        }
    }
}
```

**Entregáveis:**
- ✅ Arquitetura MVC implementada
- ✅ Separação de responsabilidades
- ✅ Código mais testável

---

#### Sprint 3.3 - Database Layer (Semana 6)

**Tasks:**

- [ ] **3.3.1 - Migrar para PDO**
  - Criar Database service com PDO
  - Substituir todas conexões MySQLi
  - Implementar connection pooling
  - **Prazo:** Dias 1-2
  - **Esforço:** 8 horas

- [ ] **3.3.2 - Criar Sistema de Migrations**
  - Implementar runner de migrations
  - Criar migrations para tabelas existentes
  - Adicionar seeds para desenvolvimento
  - **Prazo:** Dias 2-4
  - **Esforço:** 10 horas

- [ ] **3.3.3 - Implementar Query Builder**
  - Criar abstração para queries comuns
  - Adicionar validação de queries
  - Implementar pagination helper
  - **Prazo:** Dias 4-5
  - **Esforço:** 12 horas

**Entregáveis:**
- ✅ PDO em toda aplicação
- ✅ Migrations versionadas
- ✅ Query Builder funcional

---

### Fase 4: Segurança Avançada (Semana 7) 🔒

#### Sprint 4.1 - Autenticação e Autorização

**Tasks:**

- [ ] **4.1.1 - Implementar Sessões Seguras**
  - Configurar flags de segurança
  - Implementar regeneração de ID
  - Adicionar timeout de sessão
  - **Prazo:** Dia 1
  - **Esforço:** 4 horas

```php
class SessionManager {
    public function start() {
        ini_set('session.cookie_httponly', 1);
        ini_set('session.cookie_secure', 1);
        ini_set('session.cookie_samesite', 'Strict');
        ini_set('session.use_strict_mode', 1);
        
        session_start();
        
        if (!$this->isValidSession()) {
            $this->destroy();
            $this->start();
        }
        
        session_regenerate_id(true);
    }
    
    private function isValidSession() {
        return isset($_SESSION['created_at']) 
            && (time() - $_SESSION['created_at'] < 3600);
    }
}
```

- [ ] **4.1.2 - Implementar RBAC**
  - Criar tabelas de roles e permissions
  - Implementar middleware de autorização
  - Adicionar verificações em controllers
  - **Prazo:** Dias 2-3
  - **Esforço:** 10 horas

- [ ] **4.1.3 - CSRF Protection**
  - Gerar tokens CSRF
  - Validar em todos os formulários
  - Adicionar helper para views
  - **Prazo:** Dia 4
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ Sistema de sessões robusto
- ✅ RBAC implementado
- ✅ CSRF protection ativo

---

#### Sprint 4.2 - Headers e Rate Limiting

**Tasks:**

- [ ] **4.2.1 - Implementar Security Headers**
  - Criar middleware de headers
  - Configurar CSP adequado
  - Testar em produção
  - **Prazo:** Dia 1
  - **Esforço:** 5 horas

- [ ] **4.2.2 - Rate Limiting**
  - Implementar rate limiter (Redis ou arquivo)
  - Aplicar em endpoints sensíveis
  - Adicionar resposta 429
  - **Prazo:** Dias 2-3
  - **Esforço:** 8 horas

- [ ] **4.2.3 - Logging de Segurança**
  - Configurar Monolog
  - Logar eventos críticos
  - Implementar alertas
  - **Prazo:** Dia 4
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ Headers de segurança configurados
- ✅ Rate limiting ativo
- ✅ Sistema de logging robusto

---

### Fase 5: Testes e Qualidade (Semana 8) ✅

#### Sprint 5.1 - Testes Automatizados

**Tasks:**

- [ ] **5.1.1 - Setup de Testes**
  - Configurar PHPUnit
  - Criar helpers de teste
  - Setup de database de teste
  - **Prazo:** Dia 1
  - **Esforço:** 4 horas

- [ ] **5.1.2 - Testes Unitários**
  - Testar Models
  - Testar Services
  - Testar Validators
  - **Prazo:** Dias 2-3
  - **Esforço:** 12 horas

- [ ] **5.1.3 - Testes de Integração**
  - Testar fluxos completos
  - Testar autenticação
  - Testar autorização
  - **Prazo:** Dias 4-5
  - **Esforço:** 12 horas

**Cobertura Mínima:** 70%

**Exemplo de Teste:**
```php
class AuthServiceTest extends TestCase {
    public function testPreventsSQLInjection() {
        $payload = "admin' OR '1'='1' --";
        $result = $this->authService->login($payload, 'password');
        $this->assertFalse($result);
    }
    
    public function testRateLimiting() {
        for ($i = 0; $i < 6; $i++) {
            $this->authService->login('user', 'wrong');
        }
        
        $this->expectException(TooManyAttemptsException::class);
        $this->authService->login('user', 'wrong');
    }
}
```

**Entregáveis:**
- ✅ Suite de testes configurada
- ✅ >70% de cobertura
- ✅ CI/CD pipeline rodando testes

---

#### Sprint 5.2 - Análise Estática e Code Quality

**Tasks:**

- [ ] **5.2.1 - Configurar PHPStan**
  - Instalar PHPStan
  - Configurar nível 8
  - Corrigir issues encontrados
  - **Prazo:** Dias 1-2
  - **Esforço:** 6 horas

- [ ] **5.2.2 - Code Sniffer**
  - Configurar PSR-12
  - Corrigir violações
  - Adicionar ao CI
  - **Prazo:** Dia 2
  - **Esforço:** 4 horas

- [ ] **5.2.3 - Security Scanning**
  - Configurar OWASP Dependency Check
  - Configurar SonarQube
  - Resolver issues críticos
  - **Prazo:** Dias 3-4
  - **Esforço:** 8 horas

**Entregáveis:**
- ✅ PHPStan level 8 passing
- ✅ PSR-12 compliance
- ✅ Security scan limpo

---

### Fase 6: Documentação e Deploy (Semanas 9-10) 📚

#### Sprint 6.1 - Documentação

**Tasks:**

- [ ] **6.1.1 - Documentação de API**
  - Documentar todos endpoints
  - Criar exemplos de uso
  - Adicionar Postman collection
  - **Prazo:** Dias 1-2
  - **Esforço:** 8 horas

- [ ] **6.1.2 - Guia de Desenvolvimento**
  - Setup local
  - Arquitetura
  - Convenções de código
  - **Prazo:** Dias 3-4
  - **Esforço:** 8 horas

- [ ] **6.1.3 - Security Guidelines**
  - Documentar práticas de segurança
  - Checklist de PR
  - Incident response plan
  - **Prazo:** Dia 5
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ README completo
- ✅ Documentação técnica
- ✅ Guias de segurança

---

#### Sprint 6.2 - CI/CD e Deploy

**Tasks:**

- [ ] **6.2.1 - GitHub Actions**
  - Configurar pipeline de testes
  - Configurar security scanning
  - Deploy automático
  - **Prazo:** Dias 1-2
  - **Esforço:** 8 horas

```yaml
name: CI/CD Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.1'
      - name: Install dependencies
        run: composer install
      - name: Run tests
        run: vendor/bin/phpunit
      - name: Run PHPStan
        run: vendor/bin/phpstan analyse
      - name: Security scan
        run: vendor/bin/security-checker security:check
```

- [ ] **6.2.2 - Deploy para Staging**
  - Configurar ambiente de staging
  - Teste completo
  - Performance testing
  - **Prazo:** Dias 3-4
  - **Esforço:** 10 horas

- [ ] **6.2.3 - Deploy para Produção**
  - Preparar checklist
  - Executar deploy
  - Monitoramento pós-deploy
  - **Prazo:** Dia 5
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ CI/CD funcional
- ✅ Ambientes configurados
- ✅ Aplicação em produção

---

### Fase 7: Monitoramento e Manutenção (Semanas 11-12) 📊

#### Sprint 7.1 - Observabilidade

**Tasks:**

- [ ] **7.1.1 - Logging Centralizado**
  - Configurar agregação de logs
  - Setup de alertas
  - Dashboards
  - **Prazo:** Dias 1-2
  - **Esforço:** 8 horas

- [ ] **7.1.2 - Métricas de Performance**
  - Implementar APM
  - Configurar alertas de performance
  - Otimizações baseadas em dados
  - **Prazo:** Dias 3-4
  - **Esforço:** 10 horas

- [ ] **7.1.3 - Security Monitoring**
  - IDS/IPS configuration
  - Security event monitoring
  - Incident response procedures
  - **Prazo:** Dia 5
  - **Esforço:** 8 horas

**Entregáveis:**
- ✅ Logs centralizados
- ✅ Métricas em tempo real
- ✅ Alertas configurados

---

#### Sprint 7.2 - Hardening Final

**Tasks:**

- [ ] **7.2.1 - Penetration Testing**
  - Contratar pen test externo
  - Executar testes internos
  - Corrigir findings
  - **Prazo:** Dias 1-3
  - **Esforço:** 16 horas

- [ ] **7.2.2 - Performance Optimization**
  - Database indexing
  - Query optimization
  - Caching strategy
  - **Prazo:** Dias 4-5
  - **Esforço:** 12 horas

- [ ] **7.2.3 - Disaster Recovery**
  - Backup strategy
  - Recovery procedures
  - Teste de restore
  - **Prazo:** Dia 5
  - **Esforço:** 6 horas

**Entregáveis:**
- ✅ Pen test report
- ✅ Performance otimizada
- ✅ DR plan documentado

---

## 📈 Métricas de Sucesso

### Segurança
- [ ] 0 vulnerabilidades críticas
- [ ] 0 vulnerabilidades altas
- [ ] <5 vulnerabilidades médias
- [ ] Pen test aprovado

### Qualidade de Código
- [ ] >70% cobertura de testes
- [ ] PHPStan level 8
- [ ] 0 violations PSR-12
- [ ] Code review em 100% dos PRs

### Performance
- [ ] <200ms tempo de resposta (p95)
- [ ] >99.9% uptime
- [ ] <1% error rate

### Documentação
- [ ] README completo
- [ ] API documentation
- [ ] Security guidelines
- [ ] Runbooks operacionais

---

## 🚨 Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Regressões durante refactoring | Alta | Alto | Testes automatizados antes de refatorar |
| Timeline estourado | Média | Médio | Buffer de 2 semanas, priorização clara |
| Descoberta de novas vulnerabilidades | Média | Alto | Pen testing contínuo, bug bounty |
| Incompatibilidade em produção | Baixa | Alto | Staging environment idêntico |
| Resistência a mudanças | Baixa | Médio | Documentação clara, treinamento |

---

## 📝 Checklist de Conclusão

### Segurança ✅
- [ ] Todas vulnerabilidades críticas corrigidas
- [ ] Todas vulnerabilidades altas corrigidas
- [ ] Headers de segurança implementados
- [ ] CSRF protection ativo
- [ ] Rate limiting configurado
- [ ] Logging de segurança funcionando
- [ ] Pen test aprovado

### Arquitetura ✅
- [ ] Arquitetura MVC implementada
- [ ] Composer e autoloading
- [ ] Gerenciamento de configurações
- [ ] Database migrations
- [ ] RBAC implementado

### Qualidade ✅
- [ ] >70% cobertura de testes
- [ ] PHPStan level 8 passing
- [ ] PSR-12 compliance
- [ ] CI/CD pipeline ativo
- [ ] Code review process

### Documentação ✅
- [ ] README atualizado
- [ ] API documentation
- [ ] Security guidelines
- [ ] Developer guide
- [ ] Runbooks

### Deploy ✅
- [ ] Staging environment
- [ ] Production deployment
- [ ] Monitoring configurado
- [ ] Backup strategy
- [ ] Disaster recovery plan

---

## 🎓 Lições Aprendidas

_Seção a ser preenchida ao final do projeto_

### O que funcionou bem
- TBD

### O que poderia melhorar
- TBD

### Recomendações para próximos projetos
- TBD

---

## 📞 Contatos e Recursos

**Responsável pelo Projeto:** Tiago Alves  
**Email:** [seu-email]  
**GitHub:** https://github.com/tiagoralves/secure-code-review

**Recursos:**
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- PHP Security Guide: https://phptherightway.com/#security
- Laravel Security: https://laravel.com/docs/security

---

**Última atualização:** 2025-02-23  
**Versão do documento:** 1.0  
**Status:** 🔄 Em Progresso
