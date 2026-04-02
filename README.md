mkdir -p \~/hookingSYS.sh
cd \~/hookingSYS.sh

cp ../hooking_sys.sh .

cat > README.md << 'EOL'
# 🔍 hookingSYS.sh

Scanner para análise de arquivos **sysdiagnose** do iOS no Termux.

**Detecta:**
- Proxy e configurações de rede
- VPN e túneis
- Perfis de configuração
- Sinais de Jailbreak, Hooks, Tweaks e Cheats

### Como usar:
```bash
cd /pasta/do/sysdiagnose_extraido
\~/hookingSYS.sh/hooking_sys.sh
