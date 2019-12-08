For those of you who would like to run Dialogflow I provide you with a sample code to help you to get started please be sure to choose V1 or V2:

Just edit **routes/botman.php**
```
<?php
use App\Http\Controllers\BotManController;
use BotMan\BotMan\BotMan;
use BotMan\BotMan\Middleware\DialogflowV2;
//use BotMan\BotMan\Middleware\Dialogflow;
use App\Http\Middleware\AddTypingMiddleware;

$botman = resolve('botman');

$middleware = new AddTypingMiddleware();
$botman->middleware->sending($middleware);

$dialogflow = DialogflowV2::create('en')->listenForAction();
//$dialogflow = Dialogflow::create('env(DF_TOKEN','en')->listenForAction(); //Please add this line into your .env DF_TOKEN=client access token
$botman->middleware->received($dialogflow);

$botman->hears('input.welcome|input.unknown', function (BotMan $bot) {
        $extras = $bot->getMessage()->getExtras();
        $apiReply = $extras['apiReply'];
        $apiAction = $extras['apiAction'];
        $apiIntent = $extras['apiIntent'];
        $bot->reply($apiReply);
    })->middleware($dialogflow);
```