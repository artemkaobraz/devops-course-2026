# Мониторинг DevOps VM

Скопируйте каталог на учебную VM, откройте его по SSH и запустите стек.

```bash
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

На компьютере откройте SSH-туннель. Здесь `devops` — настроенный SSH-алиас VM.

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:3000:127.0.0.1:3000 \
  -L 127.0.0.1:9090:127.0.0.1:9090 devops
```

Откройте [Grafana](http://127.0.0.1:3000) и [Prometheus](http://127.0.0.1:9090/targets).
При первом входе в Grafana смените пароль администратора. Импортируйте `dashboard.json` в Grafana.
Источник Prometheus с UID `prometheus-lab` добавляется при запуске.

Для остановки используйте `sudo docker compose down`. Именованные тома сохранят метрики
Prometheus и настройки Grafana. cAdvisor запускается с расширенными правами только на учебной VM.
