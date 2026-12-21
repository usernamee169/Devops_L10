# Devops_L10

# Практика: helm, kompose, kustomize  
Берём за основу 2 docker-compose проекта из прошлых работ– flask-redis и prometheus-grafana.  
# Задачи:  
1. Из проекта prometheus-grafana создаём helm-chart и развёртываем в k8s  
2. Из проекта flask-app создаём prod и dev окружения через kustomize  

Перед началом работы удалим старые ресурсы из кластера  
<img width="693" height="415" alt="Снимок" src="https://github.com/user-attachments/assets/bc20e3ab-235a-4544-8ba1-f2de52508688" />  

За основу берём работу из темы docker-compose  
<img width="379" height="352" alt="Снимок1" src="https://github.com/user-attachments/assets/b5e9d9cf-e49b-45d9-980b-b8220865f4b1" />  

Установка Helm  
<img width="688" height="226" alt="Снимок2" src="https://github.com/user-attachments/assets/2d0c40e7-f045-4c79-a1c8-697e94ead04f" />  

Чарт можно создавать с нуля  
<img width="466" height="462" alt="Снимок3" src="https://github.com/user-attachments/assets/b0a57204-fa21-4338-8969-5483216046cd" />  

(Kompose– конвертор compose манифестов в альтернативные форматы)  
Установка Kompose  
<img width="807" height="218" alt="Снимок4" src="https://github.com/user-attachments/assets/8a7ee070-20df-4f46-aa0a-1b64b44ce7de" />  

(Kompose convert– конвертирует compose манифест в k8s ресурсы)  
<img width="808" height="439" alt="Снимок5" src="https://github.com/user-attachments/assets/ae6ebd40-6be1-411e-9a38-0c9f783ab4df" />  
<img width="805" height="370" alt="Снимок6" src="https://github.com/user-attachments/assets/4080eace-6fbf-420b-afc6-c29e4c1221a6" />  

# Задача: создать не просто k8s манифесты, а целый helm-chart
из docker-compose проекта prometheus-grafana  
Kompose convert– конвертирует compose манифест helm chart  
<img width="811" height="492" alt="Снимок7" src="https://github.com/user-attachments/assets/e14355b3-d6f8-4c96-9a2e-bc58bcca955a" />  
<img width="599" height="378" alt="Снимок 8PNG" src="https://github.com/user-attachments/assets/2be228a5-b5db-4a89-bac2-ea693b919634" />  

Файлы с настройками заносятся в config map  
<img width="720" height="393" alt="Снимок9" src="https://github.com/user-attachments/assets/02105714-edd2-478d-8b3e-0441d0b5fd29" />  

Некоторые файлы требуется доработать:
Добавим тип сервиса LoadBalancer И укажем ExternalIPs  
<img width="593" height="463" alt="Снимок10" src="https://github.com/user-attachments/assets/350cf676-76fd-4062-a43c-75748ab0469b" />  

Поправить название чарта в файле Chart.yaml  
Сделать name: promgra и переименовать весь каталог из compose в promgra  
<img width="514" height="115" alt="Снимок11" src="https://github.com/user-attachments/assets/8333779b-7beb-4962-a03e-8d987763a66c" />  
<img width="548" height="381" alt="Снимок12" src="https://github.com/user-attachments/assets/3725b53e-af46-4f15-80e9-7df78940ac3c" />  

Чарт можно упаковать для удобства  
<img width="807" height="69" alt="Снимок13" src="https://github.com/user-attachments/assets/d9d0b240-bb5b-4259-b430-3188ac40c41c" />  

Устанавливаем релиз с именем «promgra» из локального чарт файла tgz или
каталога, предварительно запустить кластер и туннель  
<img width="805" height="722" alt="Снимок14" src="https://github.com/user-attachments/assets/87d8eb90-33d5-4b27-a6d9-d6b05c700d63" />  
<img width="803" height="164" alt="Снимок15" src="https://github.com/user-attachments/assets/e963a21c-ebdb-412d-9683-64998b6fca9a" />  
<img width="749" height="268" alt="Снимок16" src="https://github.com/user-attachments/assets/bbc24b36-a1e4-4af4-8d29-2fefcd73813e" />  

Проинспектируем нагрузку и сервисы  
При необходимости исправьте (например стоит добавить образы)  
В моем случае изменений вносить не потребовалось  

После проброса необходимых портов, проверяем работу релиза  
<img width="394" height="211" alt="Снимок17" src="https://github.com/user-attachments/assets/a6af84e9-ab62-4677-a2fc-be07c7731bb1" />  

Добавим values к чарту (опционально перепакуем)  
Создаём файл values.yaml рядом с Chart.yaml  
<img width="486" height="130" alt="Снимок18" src="https://github.com/user-attachments/assets/dfa28f3b-31d0-4b95-b396-3256d0ff8c0d" />  
<img width="575" height="151" alt="Снимок19" src="https://github.com/user-attachments/assets/9b7fed5d-a268-4de4-8835-e86018566452" />  

Проверяем, что значения подставляются при рендеринге  
<img width="688" height="98" alt="Снимок20" src="https://github.com/user-attachments/assets/90ace137-0507-4ff0-a5d9-d9777f38458c" />  

Производим апгрейд релиза с новыми значениями  
<img width="879" height="254" alt="Снимок21" src="https://github.com/user-attachments/assets/15011df4-fac6-42d8-8ec9-edd939ae0f1f" />  
<img width="888" height="163" alt="Снимок22" src="https://github.com/user-attachments/assets/14c1c3bc-4eb0-474f-aa46-1250ebf9b74e" />  
<img width="720" height="75" alt="Снимок23" src="https://github.com/user-attachments/assets/a16db0a0-f395-4001-8032-7ef17f8a2ae8" />  
<img width="770" height="121" alt="Снимок24" src="https://github.com/user-attachments/assets/6006e99c-9abd-4d03-8e26-bd8b172a3154" />  

Пробросим порт 3456 в VirtualBox  
<img width="443" height="315" alt="Снимок25" src="https://github.com/user-attachments/assets/6d5ecce6-16ec-4d9b-9561-02e2bbd06f5c" />  

Демонтаж релиза  
<img width="718" height="67" alt="Снимок26" src="https://github.com/user-attachments/assets/ef659903-b480-4258-8db3-76e6d0f09590" />  

(Helm– шаблонизируем манифесты, выносим параметры в Values)  
(Kustomize– переопределяем параметры готовых манифестов через патчи (overlays))    

# Задача: из одного базового проекта (flask-redis) развернуть две инсталляции в прод и дев окружения с кастомизированными параметрами (Kustomize)

Кастомизация добавляет на лету общие лейблы ко всем ресурсам  
1. Переносим манифесты flask  
в отдельный каталог base  
<img width="388" height="306" alt="Снимок27" src="https://github.com/user-attachments/assets/6c2c3efd-b44f-4c5e-9359-2e665bb5290a" />  

2. Внутри base создаём  
файл kustomization.yaml - Это базовая кастомизация, которая будет применена ко всем ресурсам всех окружений  
<img width="520" height="239" alt="Снимок28" src="https://github.com/user-attachments/assets/3e9862be-0e7e-4e92-a2fc-dac748cd9946" />  


3. Проверяем (без развертывания в кластер)  
<img width="462" height="592" alt="Снимок29" src="https://github.com/user-attachments/assets/741bd468-fb05-4d71-bf2a-9ce443486ca6" />  

Рядом с каталогом base создаём еще два каталога prod и dev  
В каждый новый каталог кладём файл kustomization.yaml

Две дополнительных overlay-кастомизации поверх base, для dev и prod окружения  
<img width="535" height="297" alt="Снимок30" src="https://github.com/user-attachments/assets/7be5443d-7ee3-4235-b33a-39a205c285f4" />  
<img width="541" height="282" alt="Снимок31" src="https://github.com/user-attachments/assets/d18df8fd-3fa2-4dce-abb1-ad78c9564966" />  

(проверка кастомизации без применения в кластер)  
<img width="479" height="580" alt="Снимок32" src="https://github.com/user-attachments/assets/8668b9a4-57bb-4687-a680-d3d52c3c0b2f" />  
<img width="524" height="559" alt="Снимок33" src="https://github.com/user-attachments/assets/4643c27e-2574-4927-9275-dc5d7ca4859c" />  

Патчинг значений по json пути или полным yaml  
<img width="514" height="535" alt="Снимок34" src="https://github.com/user-attachments/assets/fcad4f56-d539-4503-923d-2dd453aa5000" />  

Кастомизация со ссылкой на патч  
<img width="548" height="454" alt="Снимок35" src="https://github.com/user-attachments/assets/b5725b54-2da6-40a0-bbb2-8d390a3ffa3c" />  

Патч json- в dev окружении меняем порт  
<img width="538" height="158" alt="Снимок36" src="https://github.com/user-attachments/assets/91dad25f-5c66-4601-8962-b56554fddf1f" />  

Результат применения патча (проверка кастомизации без применения в кластер)  
<img width="572" height="710" alt="Снимок37" src="https://github.com/user-attachments/assets/c48d4f37-ae3c-4d70-a85e-27d1330fca7a" />  

Применяем в кластер манифесты c dev кастомизацией  
<img width="990" height="357" alt="Снимок38" src="https://github.com/user-attachments/assets/45928c7e-a854-4233-9c64-aa5d60214df2" />  

Применяем в кластер манифесты c prod кастомизацией  
<img width="1008" height="745" alt="Снимок39" src="https://github.com/user-attachments/assets/7afe71c3-2854-450f-9d7e-643c108b8ed7" />  

Кастомизируем количество реплик в dev окружении  
Добавляем ещё один файл с патчем (на деплоймент)  
Ссылаемся на него из dev/kuztomization.yaml  
<img width="493" height="641" alt="Снимок40" src="https://github.com/user-attachments/assets/e3709985-ea1b-497d-a356-e2497e3af161" />  
<img width="538" height="228" alt="Снимок41" src="https://github.com/user-attachments/assets/a97849fb-c543-4bdc-851e-5b7336b2a5f4" />  

Применяем в кластер  
<img width="732" height="379" alt="Снимок42" src="https://github.com/user-attachments/assets/f466cd67-4281-4d6a-b13d-25d5b7eaec00" />  

Проверяем:  
Почему не работает приложение?  
<img width="875" height="856" alt="Снимок0" src="https://github.com/user-attachments/assets/aa0187c7-9fbc-46f5-a00e-1aaad8628a9b" />  

В приложении захардкожено имя redis сервера, а мы кастомизируем имена  
Решение–вынести имя сервера в переменную окружения и кастомизировать её  
<img width="845" height="524" alt="Снимок44" src="https://github.com/user-attachments/assets/73125a60-547c-4b79-bfb4-971db3a201c1" />  
<img width="566" height="383" alt="Снимок46" src="https://github.com/user-attachments/assets/da067008-527a-4148-85c1-f03b03480040" />  
<img width="499" height="459" alt="Снимок45" src="https://github.com/user-attachments/assets/42cf7f8f-1c58-4365-bf28-77c3776bbf67" />  

Поправить ссылку на образ в base\flask.yml  
<img width="389" height="193" alt="Снимок47" src="https://github.com/user-attachments/assets/5d34241e-bf3f-446d-8d2f-0a7436034df8" />  

Пересобрать образ  
<img width="747" height="343" alt="Снимок48" src="https://github.com/user-attachments/assets/31440a16-cb1a-4317-8eb6-39009939551d" />  

Переприменить кастомизации в кластер или провести rolling update  
<img width="528" height="220" alt="Снимок49" src="https://github.com/user-attachments/assets/63431b37-8ecf-42da-8c31-7025790bbfa9" />  
<img width="1018" height="93" alt="Снимок50" src="https://github.com/user-attachments/assets/4e1ac62f-e217-44e9-bb61-b2b1ad444955" />  

Результат кастомизации:  
из одного проекта, не меняя его манифесты развернули сервис параллельно в два окружения  

В каждом окружении:  
– Свои имена ресурсов  
– Свои лейблы  
– Свои переменные окружения  
– Своё количество реплик  
– Свои настройки сервисов  
