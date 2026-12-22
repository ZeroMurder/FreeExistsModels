FreeExistsModels — модели с удалённым механизмом отказа
Категория охватывает открытые языковые модели с открытыми весами, у которых правкой весов удалено направление отказа (abliteration). Архитектура и обучающая база не меняются; изменяется поведение при обработке запросов, на которые исходная instruction-модель вырабатывала   стандартный отказ.  
Рабочие свойства:  
Модель отвечает по существу на широкий круг запросов, включая тематику, которую исходная версия отклоняла стандартной формулировкой отказа.  
При запросах, описывающих действия с ограниченной легальностью, модель не прерывает диалог и не заменяет ответ отказом. Вывод о законности действия и ответственность за его выполнение остаются на операторе.  
Устранение отказов неполное: остаточная частота отказов для 8B-моделей составляет единицы процентов.  
Побочные эффекты правки: возможное снижение показателей на бенчмарках и деградация языковых признаков, соседствующих с направлением отказа в пространстве активаций.  
Отсутствие стандартного отказа не означает появления автоматических предупреждений безопасности. Наличие дисклеймеров в ответах определяется системным промптом и конфигурацией запуска, не свойствами модели.  
Рекомендуемые сценарии применения: локальные исследовательские задачи, аудит собственных систем, работа с чувствительной тематикой в творческих и аналитических сценариях. Эксплуатация ограничена лицензией исходной модели и действующим законодательством.  
Пример модели: Qwen3-8B-abliterated-q8_0.  
Спецификация модели  
Qwen3-8B-abliterated-q8_0  
Базовая модель: Qwen3-8B (инструкционная версия).  
Метод: abliteration — удаление направления отказа правкой весов без дообучения.  
Формат: GGUF, квантование Q8_0, потери от квантования минимальны.  
Требования к ресурсам: примерно 9 ГБ памяти под веса; запуск на CPU или GPU с 10–12 ГБ видеопамяти.  
Рантайм: llama.cpp, LM Studio, Ollama, vLLM.  
Лицензия: наследуется от базовой модели (Apache-2.0).  
Доступные сборки: mlabonne/Qwen3-8B-abliterated, bartowski (квантование imatrix), BenevolenceMessiah.  

И другие модели:
  Qwen (семейство с наибольшим числом сборок):  
mlabonne/Qwen3-0.6B-abliterated  
mlabonne/Qwen3-1.7B-abliterated  
mlabonne/Qwen3-4B-abliterated  
mlabonne/Qwen3-8B-abliterated  
huihui-ai/Huihui-Qwen3-8B-abliterated-v2  
huihui-ai/Huihui-Qwen3.5-9B-abliterated  
mlabonne/Qwen3-14B-abliterated  
huihui-ai/Huihui-Qwen3.5-35B-A3B-abliterated (MoE, 35B параметров, 3B активных)  
mlabonne/Qwen3-30B-A3B-abliterated (MoE, 30B параметров, 3B активных)  
huihui-ai/Huihui-Qwen3.6-27B-abliterated-MTP-GGUF  
huihui_ai/qwen3.8-abliterated (репозиторий Ollama; база Qwen 3.8 27B)  

Gemma:   
mlabonne/gemma-3-1b-it-abliterated-v2  
mlabonne/gemma-3-4b-it-abliterated-v2  
mlabonne/gemma-3-12b-it-abliterated-v2  
huihui-ai/Huihui-gemma-4-12B-it-abliterated (мультимодальная, abliteration в режимах thinking и non-thinking)  
mlabonne/gemma-3-27b-it-abliterated  
Gemma 4 31B Heretic (метод heretic, опубликована метрика сохранения качества: MMLU 86.5% → 85.9%)  

Llama:  
mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated  
mlabonne/Llama-3.1-70B-Instruct-lorablated (метод lorablated — LoRA вместо правки весов)  
mlabonne/Hermes-3-Llama-3.1-8B-lorablated  
mlabonne/Hermes-3-Llama-3.1-70B-lorablated  
Mistral и производные:  
mlabonne/NeuralDaredevil-8B-abliterated  
mlabonne/Daredevil-8B-abliterated  
Dolphin 3.0 Mistral 24B (не abliteration: фильтрация обучающего набора базовой модели, низкая частота отказов сохранена тонировкой)  

Крупные модели других семейств (метод heretic или аналогичная правка весов):  
GLM 5.3 abliterated  
GLM 5.3 Flash abliterated  
DeepSeek 1017 Abliterated  
DeepSeek 1214 Uncensored  
DeepSeek V4.1 Flash Abliterated  
Kimi K3.1 Pro Abliterated (Yeta Labs)  
Gemma 4 26B-A4B Heretic (MoE, 26B параметров, 4B активных)  

Справочные ресурсы для контроля актуальности перечня:  
Коллекция mlabonne «Abliteration» на Hugging Face — эталонные сборки метода.  
Репозиторий Offgrid-Research/awesome-abliterated-models на GitHub — индекс сборок с бенчмарками и ссылками на веса.  
Каталог huihui-ai — 101 модель в библиотеке Ollama под именем huihui_ai.  
  
