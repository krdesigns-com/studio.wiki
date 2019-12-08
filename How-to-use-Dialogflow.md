For those of you who would like to run Dialogflow I provide you with a sample code to help you to get started:

Just edit /routes/botman.php
```
<?php
use App\Http\Controllers\BotManController;
use BotMan\BotMan\BotMan;
use App\Http\Middleware\DialogflowV2;
use App\Http\Middleware\AddTypingMiddleware;
use BotMan\Drivers\Telegram\TelegramDriver;

$botman = resolve('botman');

$middleware = new AddTypingMiddleware();
$botman->middleware->sending($middleware);

$dialogflow = DialogflowV2::create('en')->listenForAction();
$botman->middleware->received($dialogflow);

$botman->hears('input.welcome|input.unknown|input.city', function (BotMan $bot)$
        $extras = $bot->getMessage()->getExtras();
        $apiReply = $extras['apiReply'];
        $apiAction = $extras['apiAction'];
        $apiIntent = $extras['apiIntent'];
        $bot->reply($apiReply);
    })->middleware($dialogflow);
```