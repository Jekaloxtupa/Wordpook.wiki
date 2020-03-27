### ## **Информация относительно кода Wordbook, для чайников.**

Таймер:
`  
from vkbottle import Bot, Message
import time

@bot.on.message_handler(text='(убирайте скорость, херачите наименование команды)', lower=True)
async def speed_ans(ans: Message):
    timer = time.time()
    await ans('сюда херачите сообщение, уведомляющее пользователя о начале теста скорости')
    await ans(f'(убирайте скобки, ставите текст уведмоляющий о конце теста) {(time.time()-timer)} сек.')`

