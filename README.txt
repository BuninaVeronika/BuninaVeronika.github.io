Конверт на 2027 год

Для запуска из Telegram разместите index.html и папку stories рядом на доступном HTTPS-хостинге.
Путь к папке stories вычисляется относительно URL приложения. Если адрес ведёт на папку, завершите URL символом /.
В BotFather укажите адрес страницы приложения, если меняется хостинг или путь.
Файл _headers предназначен для хостингов, поддерживающих этот формат. Для Nginx добавьте rules из nginx-story.conf.
Проверьте, что GET на любой PNG из stories отдаёт Content-Disposition: attachment и Access-Control-Allow-Origin: https://web.telegram.org.
Telegram показывает системное подтверждение загрузки. На старых клиентах приложение открывает HTTPS-ссылку на файл средствами Telegram.
