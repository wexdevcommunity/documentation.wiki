Данный API предоставляет возможность торговать на бирже и получать информацию об аккаунте.

Для использования данного API необходимо создать API-ключ.
API-ключ можно создать в профиле, раздел API-ключи. После создания API-ключа вам выдается ключ и секрет.
Обратите внимание на то, что получить секрет ключа можно только в первый час после создания ключа.
Данные API-ключа используются для аутентификации.

Все запросы к TradeAPI идут по следующему URL: https://wex.nz/tapi
Имя метода отправляется посредством POST-параметра method.
Все параметры методов отправляется через POST-параметры.
Все ответы от сервера приходят в формате JSON.
Для каждого запроса необходима аутентификация. Как произвести аутентификацию можно прочитать в соответствующем разделе данной документации.

При успешном выполнении запроса приходит ответ типа:
```json
{
	"success":1,
	"return":{<ответ>}
}
```

Ответ при ошибке:
```json
{
	"success":0,
	"error":"<ошибка>"
}
```

Так же при ошибке может придти ответ не в JSON формате. Как правило это случается при превышении лимитов к API либо при непредвиденных ошибках.

[Аутентификация](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/Auth.md)

**Методы**:
- [ActiveOrders](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/ActiveOrders.md) - Метод возращает список ваших активных ордеров.
- [CancelOrder](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/CancelOrder.md) - Метод отменяет ордер.
- [CoinDepositAddress](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/CoinDepositAddress.md) - Метод предназначен для получения депозитного адреса криптовалюты.
- [CreateCoupon](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/CreateCoupon.md) - Метод предназначен для создания купонов.
- [getInfo](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/getInfo.md) - Метод возвращает информацию о текущем балансе пользователя, привилегиях API-ключа, количество открытых ордеров и время сервера.
- [OrderInfo](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/OrderInfo.md) - Метод возвращает информацию о конкретном ордере.
- [RedeemCoupon](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/RedeemCoupon.md) - Метод предназначен для погашения купонов.
- [Trade](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/Trade.md) - Основной метод используя который можно создавать ордера и торговать на бирже.
- [TradeHistory](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/TradeHistory.md) - Возвращает историю сделок.
- [TransHistory](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/TransHistory.md) - Возвращает историю транзакций.
- [WithdrawCoin](https://github.com/WEXnz/wexapidoc/tree/master/ru/apiv1/WithdrawCoin.md) - Метод предназначен для вывода криптовалюты.
