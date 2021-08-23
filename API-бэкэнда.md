Получение списка категорий 
GET /categories
Параметры отсутствуют

Получение цитат из категории
GET /categories/{id}/quotes
Параметры:
id - идентификатор категории 

Получение рандомной цитаты из категории 
GET /categories/{id}/quotes/random 
Параметры:
id - идентификатор категории

Добавление новой цитаты
POST /quotes
Параметры: tag, author, country, year