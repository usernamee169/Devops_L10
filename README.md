# Devops_L10

Практика: helm, kompose, kustomize
Берём за основу 2 docker-compose проекта из прошлых работ– flask-redis и
prometheus-grafana.
Задачи:
1. Из проекта prometheus-grafana создаём helm-chart и развёртываем в k8s
2. Из проекта flask-app создаём prod и dev окружения через kustomize

Перед началом работы удалим старые ресурсы из кластера
<img width="693" height="415" alt="Снимок" src="https://github.com/user-attachments/assets/bc20e3ab-235a-4544-8ba1-f2de52508688" />

За основу берём работу из темы docker-compose
<img width="379" height="352" alt="Снимок1" src="https://github.com/user-attachments/assets/b5e9d9cf-e49b-45d9-980b-b8220865f4b1" />



Установка Helm
<img width="688" height="226" alt="Снимок2" src="https://github.com/user-attachments/assets/2d0c40e7-f045-4c79-a1c8-697e94ead04f" />

Чарт можно создавать с нуля
Пример– создается базовая структура каталогов и шаблоны файлов
<img width="466" height="462" alt="Снимок3" src="https://github.com/user-attachments/assets/b0a57204-fa21-4338-8969-5483216046cd" />

Kompose– конвертор compose манифестов в альтернативные форматы
Установка Kompose
<img width="807" height="218" alt="Снимок4" src="https://github.com/user-attachments/assets/8a7ee070-20df-4f46-aa0a-1b64b44ce7de" />

Kompose convert– конвертирует compose манифест в k8s ресурсы
<img width="808" height="439" alt="Снимок5" src="https://github.com/user-attachments/assets/ae6ebd40-6be1-411e-9a38-0c9f783ab4df" />
<img width="805" height="370" alt="Снимок6" src="https://github.com/user-attachments/assets/4080eace-6fbf-420b-afc6-c29e4c1221a6" />

Задача: создать не просто k8s манифесты, а целый helm-chart
из docker-compose проекта prometheus-grafana
Kompose convert– конвертирует compose манифест helm chart
<img width="811" height="492" alt="Снимок7" src="https://github.com/user-attachments/assets/e14355b3-d6f8-4c96-9a2e-bc58bcca955a" />
<img width="599" height="378" alt="Снимок 8PNG" src="https://github.com/user-attachments/assets/2be228a5-b5db-4a89-bac2-ea693b919634" />

Файлы с настройками заносятся в config map
<img width="720" height="393" alt="Снимок9" src="https://github.com/user-attachments/assets/02105714-edd2-478d-8b3e-0441d0b5fd29" />

Некоторые файлы требуется доработать
Добавим тип сервиса LoadBalancer
И укажем ExternalIPs
<img width="593" height="463" alt="Снимок10" src="https://github.com/user-attachments/assets/350cf676-76fd-4062-a43c-75748ab0469b" />

Поправить название чарта в файле Chart.yaml
Сделать name: promgra
И переименовать весь каталог из compose в promgra
<img width="514" height="115" alt="Снимок11" src="https://github.com/user-attachments/assets/8333779b-7beb-4962-a03e-8d987763a66c" />
<img width="548" height="381" alt="Снимок12" src="https://github.com/user-attachments/assets/3725b53e-af46-4f15-80e9-7df78940ac3c" />

Чарт можно упаковать для удобства
Выполняем команду на уровень выше от чарта
<img width="807" height="69" alt="Снимок13" src="https://github.com/user-attachments/assets/d9d0b240-bb5b-4259-b430-3188ac40c41c" />

Устанавливаем релиз с именем «promgra» из локального чарт файла tgz или
каталога, предварительно запустить кластер и туннель
<img width="805" height="722" alt="Снимок14" src="https://github.com/user-attachments/assets/87d8eb90-33d5-4b27-a6d9-d6b05c700d63" />
<img width="803" height="164" alt="Снимок15" src="https://github.com/user-attachments/assets/e963a21c-ebdb-412d-9683-64998b6fca9a" />
<img width="749" height="268" alt="Снимок16" src="https://github.com/user-attachments/assets/bbc24b36-a1e4-4af4-8d29-2fefcd73813e" />

Проинспектируйте нагрузку и сервисы
При необходимости исправьте (например стоит добавить образы)
В моем случае изменений вносить не потребовалось

После проброса необходимых портов, проверяем работу релиза
<img width="394" height="211" alt="Снимок17" src="https://github.com/user-attachments/assets/a6af84e9-ab62-4677-a2fc-be07c7731bb1" />

Добавим values к чарту (опционально перепакуем)
.....
Создаём файл values.yaml рядом с Chart.yaml
<img width="486" height="130" alt="Снимок18" src="https://github.com/user-attachments/assets/dfa28f3b-31d0-4b95-b396-3256d0ff8c0d" />

<img width="575" height="151" alt="Снимок19" src="https://github.com/user-attachments/assets/9b7fed5d-a268-4de4-8835-e86018566452" />

Проверяем, что значения подставляются при рендеринге
<img width="688" height="98" alt="Снимок20" src="https://github.com/user-attachments/assets/90ace137-0507-4ff0-a5d9-d9777f38458c" />

Производим апгрейд релиза с новыми значениями
Для примера– переопределим порт при апгрейде на 3456
<img width="879" height="254" alt="Снимок21" src="https://github.com/user-attachments/assets/15011df4-fac6-42d8-8ec9-edd939ae0f1f" />
<img width="888" height="163" alt="Снимок22" src="https://github.com/user-attachments/assets/14c1c3bc-4eb0-474f-aa46-1250ebf9b74e" />
<img width="720" height="75" alt="Снимок23" src="https://github.com/user-attachments/assets/a16db0a0-f395-4001-8032-7ef17f8a2ae8" />
<img width="770" height="121" alt="Снимок24" src="https://github.com/user-attachments/assets/6006e99c-9abd-4d03-8e26-bd8b172a3154" />

Пробросим порт 3456 в VirtualBox
<img width="443" height="315" alt="Снимок25" src="https://github.com/user-attachments/assets/6d5ecce6-16ec-4d9b-9561-02e2bbd06f5c" />

Демонтаж релиза
<img width="718" height="67" alt="Снимок26" src="https://github.com/user-attachments/assets/ef659903-b480-4258-8db3-76e6d0f09590" />

Helm– шаблонизируем манифесты, выносим параметры в Values
Kustomize– переопределяем параметры готовых манифестов через патчи (overlays)

Задача: из одного базового проекта (flask-redis) развернуть две
инсталляции в прод и дев окружения
с кастомизированными параметрами (Kustomize)

Кастомизация добавляет на лету общие лейблы ко всем ресурсам
1. Переносим манифесты flask
в отдельный каталог base
<img width="388" height="306" alt="Снимок27" src="https://github.com/user-attachments/assets/6c2c3efd-b44f-4c5e-9359-2e665bb5290a" />

2. Внутри base создаём
файл kustomization.yaml:
Это базовая кастомизация, которая будет применена
ко всем ресурсам всех окружений
...

3. Проверяем (без развертывания в
кластер)
