``require(Modules.ASR);

const generateChatId = prefix => prefix + Math.random().toString(36).substring(2, 15);

let askURL = 'https://api.chatforyou.ru/api/v1.0/ask/'; // Европа
//let askURL = 'https://api.chatforyou.ru/api/v1.0/ask/'; // США
let bot_id = 0;
let elevellabs_api_key = 'sk_20236d2b4fba7bad67e55f29554d06bd33cd118885349500';
let elevellabs_voice = 'XB0fDUnXU5powFXDhCwa';
let hello_text = 'Добрый день! Я психолог с искусственным интеллектом компании Баланс души , вы оставили заявку на психологический разбор , могу задать вам пару вопросов?';

let chat_id;
let ai_busy = false;
let dialog_started = false;
let call, asr;
let isPlayingResponse = false; // Флаг для отслеживания воспроизведения ответа

// List of universal phrases
const universalPhrases = [
    'Одну минутку, я обдумаю свой ответ.',
    'Хорошо, я вас услышал!',
    'Да, да, мне понятен ваш вопрос!',
    'Понятно, секундочку.',
    'Мне нужно немного времени на ответ.',
    'Еще немного, я скоро отвечу.',
    'Ваш запрос обрабатывается, пожалуйста, подождите.',
    'Дайте мне минутку подумать над ответом.',
    'Собираю информацию для ответа на ваш вопрос.',
    'Подождите минутку, я дам развернутый ответ',
    'Ммм_ окей.',
    'Ага, да да.',
    'Ээээ, да, я понял.',
    'Да, услышал.',
    'Да, принято.',
];

// Функция для выполнения API-запроса в фоновом режиме
function startDialog() {
    if (!dialog_started) {
        dialog_started = true;
        requestCompletion('🏁')
            .then(res => {
                if (res.code === 200) {
                    const jsData = JSON.parse(res.text);
                    // Обработка ответа от API, если нужно
                    Logger.write(`API response: ${jsData.done}`);
                }
            })
            .catch(error => {
                Logger.write(`Error during API call: ${error}`);
            });
    }
}

// Function to shuffle an array using Fisher-Yates algorithm
function shuffle(array) {
    let shuffled = array.slice();
    for (let i = shuffled.length - 1; i > 0; i--) {
        let j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
    }
    return shuffled;
}

// Initialize shuffled phrases and index
let shuffledPhrases = shuffle(universalPhrases);
let phraseIndex = 0;

// Function to send a random universal phrase without repetition
function sendRandomPhrase(call) {
    if (phraseIndex >= shuffledPhrases.length) {
        shuffledPhrases = shuffle(universalPhrases);
        phraseIndex = 0;
    }
    const phrase = shuffledPhrases[phraseIndex];
    phraseIndex++;
    Logger.write(`sendRandomPhrase: ${phrase}`);
    sendMessageText(call, phrase);
}

function sendMessageText(call, text) {
    const textToSynthesize = encodeURIComponent(text);
    var tts_url = `https://api.chatforyou.ru/api/v1.0/tts?token=dai-tts-3605ae6627c857bbaa9c249864522b8a&voice=${elevellabs_voice}&text=${textToSynthesize}&apikey=${elevellabs_api_key}`;
    Logger.write(`tts_url: ${tts_url}`);
    const speechSynthesisApiUrl = tts_url;
    Net.httpRequest(speechSynthesisApiUrl, (res) => {
        if (res.code === 200) {
            let audioUrl = res.text;
            Logger.write(res.code + " sendMessage: " + text);
            if (call && call.startPlayback) {
                call.startPlayback(audioUrl);
            } else {
                Logger.write("Ошибка: объект call не инициализирован или недоступен.");
            }
        } else {
            Logger.write(`Ошибка: ${text} - ${res.code} - ${res.text}`);
        }
    }, {method: 'GET'});
    return 'OK';
};

const sendMessage = (call, text) => {
    call.startPlayback(text);
    return 'OK';
};

const requestCompletion = async message => {
    return Net.httpRequestAsync(askURL, {
        headers: ["Content-Type: application/json"],
        method: 'POST',
        postData: JSON.stringify({
            bot_id, chat_id, message,
            audio: `ElevenLabs: ${elevellabs_voice}`,
            elevellabs_api_key: elevellabs_api_key,
        })
    });
};

const handleASRResult = async e => {
    if (!isPlayingResponse) { // Проверяем, идет ли воспроизведение ответа
        sendRandomPhrase(call);
        if (!ai_busy) {
            ai_busy = true;
            const startTime = Date.now();
            const res = await requestCompletion(e.text);
            if (res.code === 200) {
                const jsData = JSON.parse(res.text);
                isPlayingResponse = true; // Устанавливаем флаг перед воспроизведением ответа
                sendMessage(call, jsData.done);
            }
            ai_busy = false; // Ensure ai_busy is set to false after response
        }
    }
    call.sendMediaTo(asr);
};

const handleCallConnected = async () => {
    sendMessageText(call, hello_text);
    startDialog();
    call.sendMediaTo(asr);
};

// Обработчик окончания воспроизведения аудио
const handlePlaybackFinished = () => {
    isPlayingResponse = false; // Сбрасываем флаг после завершения воспроизведения
    Logger.write("Playback finished, resetting isPlayingResponse flag.");
};

// Функция для инициализации исходящего звонка
const makeOutboundCall = (phone, script_id, bot_token, bot_hello, elevellabs_api, elevellabs_voice_id) => {
    chat_id = generateChatId('vox_');

    askURL = askURL + bot_token;
    bot_id = script_id;
    hello_text = bot_hello;
    elevellabs_api_key = elevellabs_api;
    elevellabs_voice = 'voice_id:' + elevellabs_voice_id;

    Logger.write(`Making outbound call to ${phone} with script_id: ${script_id}`);

    // Инициализация ASR
    asr = VoxEngine.createASR({
        profile: ASRProfileList.Google.ru_RU,
        singleUtterance: true
    });
    asr.addEventListener(ASREvents.Result, handleASRResult);

    // Инициализация звонка
    call = VoxEngine.callPSTN(phone, '79014684884'); // 7901XXXXXXX - замените на ваш исходящий номер
    call.addEventListener(CallEvents.Connected, handleCallConnected);
    call.addEventListener(CallEvents.Disconnected, () => VoxEngine.terminate());
    call.addEventListener(CallEvents.PlaybackFinished, handlePlaybackFinished);
};

// Обработка входящих параметров
const handleCustomData = (customData) => {
    try {
        const data = JSON.parse(customData);
        const { phone, script_id, bot_token, bot_hello, elevellabs_api, elevellabs_voice_id } = data;
        Logger.write(`Received custom data: phone=${phone}, script_id=${script_id}`);
        makeOutboundCall(phone, script_id, bot_token, bot_hello, elevellabs_api, elevellabs_voice_id);
    } catch (error) {
        Logger.write(`Error parsing custom data: ${error}`);
        VoxEngine.terminate();
    }
};

// Обработчик события запуска сценария
VoxEngine.addEventListener(AppEvents.Started, () => {
    Logger.write("Scenario started. Checking for custom data...");

    // Получаем customData через VoxEngine.customData()
    const customData = VoxEngine.customData();
    if (customData) {
        Logger.write(`Custom data received: ${customData}`);
        handleCustomData(customData);
    } else {
        Logger.write("No custom data provided. Terminating.");
        VoxEngine.terminate();
    }
});
