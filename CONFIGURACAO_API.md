# 🔑 Configuração da API da NASA

## Como obter sua chave da API

1. **Acesse o site da NASA**: https://api.nasa.gov/
2. **Preencha o formulário** com suas informações
3. **Copie a chave** fornecida (formato: `abc123def456...`)

## Como configurar no projeto

### 1. Edite o arquivo de configuração

Abra o arquivo `src/config/api.ts` e substitua `SUA_CHAVE_AQUI` pela sua chave real:

```typescript
export const NASA_API_CONFIG = {
  // Substitua esta chave pela sua chave real da NASA
  API_KEY: 'gDl4xdcQzy9QyF1MFNLXBSlqfw0MbafYogU5coVZ', // ← Coloque sua chave aqui
  // ... resto da configuração
};
```

### 2. Exemplo de configuração

```typescript
export const NASA_API_CONFIG = {
  API_KEY: 'gDl4xdcQzy9QyF1MFNLXBSlqfw0MbafYogU5coVZ', // Sua chave real
  BASE_URL: 'https://api.nasa.gov/neo/rest/v1/feed',
  // ...
};
```

## ✅ Verificação

Após configurar sua chave:

1. **Reinicie o servidor** de desenvolvimento
2. **Acesse a aplicação** no navegador
3. **Verifique o console** do navegador - não deve mais aparecer o aviso sobre a chave

## 🚨 Importante

- **Nunca commite** sua chave real no Git
- **Mantenha sua chave segura** - não a compartilhe publicamente
- **Use variáveis de ambiente** em produção para maior segurança

## 🔄 Limitações da API

- **Rate Limit**: 1000 requisições por hora
- **Período máximo**: Sem limitação (removemos a limitação de 7 dias)
- **Dados**: Informações de asteroides próximos à Terra

## 🆘 Problemas comuns

### Erro: "Não foi possível acessar os dados da NASA"
- ✅ Verifique se a chave está correta
- ✅ Verifique se não há espaços extras na chave
- ✅ Verifique sua conexão com a internet

### Erro: "Rate limit exceeded"
- ⏳ Aguarde 1 hora antes de fazer novas requisições
- 🔄 Considere implementar cache para reduzir chamadas

## 📞 Suporte

Se precisar de ajuda:
- 📧 NASA API Support: api.nasa.gov
- 📚 Documentação: https://api.nasa.gov/api.html
- 🐛 Issues: Abra uma issue no repositório do projeto
