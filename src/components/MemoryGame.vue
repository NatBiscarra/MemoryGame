<template>    
    <main :class="{ 'is-paused': isPaused }">
        <header>
            <span class="player">{{ playerName }}</span>       
            <span>Tempo: <span class="timer">{{ timer }}</span></span>      
            <span>Pontos: <span class="score">{{ score }}</span></span>      
            <button class="pause-button" @click="pauseGame">{{ isPaused ? 'Continuar' : 'Pausar jogo' }}</button>
        </header>

        <div class="grid">
            <div v-for="(card, index) in shuffledCards" :key="index" class="card" :data-character="card.character"
            :class="{ 'reveal-card': card.isRevealed, 'disabled-card': card.isDisabled }" @click="handleCardClick(index)"> 
                <div class="face front" :style="{backgroundImage: `url(${card.imageUrl})`}"></div>
                <div class="face back"></div> 
            </div>
        </div>
    </main>
</template>

<script>
    import {ref, onMounted} from 'vue';
    export default{
        setup(){
            const characters = [
            'capororoca',
            'cardeal_do_banhado',
            'curicaca_real',
            'ema',
            'marreca_de_coleira',
            'papa_piri',
            'quero_quero',
            'tacha',
            'tricolino',
            'viuvinha_de_oculos',
            ];

            //Variaveis reativas (reflete o estado do tamplate)
            const playerName = ref('');
            const timer = ref(0);
            const score = ref(0);
            const isPaused = ref(false);
            const shuffledCards = ref([]); 

            // Variáveis de Controle (não reativas, não precisam atualizar o template diretamente)
            let firstCardIndex = null;
            let secondCardIndex = null;
            let loop = null;

            //funçoes auxiliares
            const updateScore = (points) => {
                score.value += points;
                if (score.value < 0) {
                    score.value = 0;
                }
            }

            const checkEndGame = () => {
                // Conta quantas cartas estão desabilitadas
                const disabledCardsCount = shuffledCards.value.filter(card => card.isDisabled).length;

                if (disabledCardsCount === 20) {
                    clearInterval(loop);
                    alert(`Parabéns, ${playerName.value}! Sua pontuação final foi de: ${score.value} pontos e seu tempo foi de: ${timer.value} segundos.`);
                }
            }

            const startTimer = () => {
                loop = setInterval(() => {
                    timer.value += 1;
                }, 1000);
            }

            //lógica principal 
            const resetCards = (match) => {             
                if (match) {  //se der match nas cartas, desabilita elas
                    shuffledCards.value[firstCardIndex].isDisabled = true;
                    shuffledCards.value[secondCardIndex].isDisabled = true;
                } else {
                    // as cartas sempre são viradas para baixo após abertas
                    shuffledCards.value[firstCardIndex].isRevealed = false;
                    shuffledCards.value[secondCardIndex].isRevealed = false;

                    shuffledCards.value[firstCardIndex].isDisabled = false;
                    shuffledCards.value[secondCardIndex].isDisabled = false;
                }
                // resetar as referências de controle
                firstCardIndex = null;
                secondCardIndex = null;
            }

            const checkCards = () => {
                const firstCharacter = shuffledCards.value[firstCardIndex].character;
                const secondCharacter = shuffledCards.value[secondCardIndex].character;

                if (firstCharacter === secondCharacter) {
                    //se acertou
                    setTimeout(() => {
                        resetCards(true); // Desabilita
                        updateScore(5);
                        checkEndGame();
                    }, 500);
                } else {
                //se errou
                    setTimeout(() => {
                        resetCards(false); // Vira de volta
                        updateScore(-1);
                    }, 500);
                }
            }
            
            const handleCardClick = (cardIndex) => { //substitui o revealCard original
                const card = shuffledCards.value[cardIndex];
                // Condições de saída (Travamento)
                if (isPaused.value || card.isRevealed || card.isDisabled || (firstCardIndex !== null && secondCardIndex !== null)) {
                    return;
                }
                            
                shuffledCards.value[cardIndex].isRevealed = true; //revela a carta clicada

                if (firstCardIndex === null) {                    
                    firstCardIndex = cardIndex;
                } else if (secondCardIndex === null) {                    
                    secondCardIndex = cardIndex;
                    checkCards();
                }
            }

            //funções de controle: pausa e inicialização
        
            const pauseGame = () => {
                isPaused.value = !isPaused.value;

                if (isPaused.value) {
                    clearInterval(loop); //para o timer
                } else {
                    startTimer(); //reinicia o timer
                }
            }

            const loadGame = () => {
                //cria a lista duplicada
                const duplicateCharacters = [...characters, ...characters];
            
                //cria os objetos de carta com o estado inicial
                const dataCards = duplicateCharacters.map(char => ({character: char,
                    imageUrl: new URL(`../assets/images/${char}.png`, import.meta.url).href, 
                    isRevealed: false, isDisabled: false
                }));

                //embaralha e atribui a lista reativa
                shuffledCards.value = dataCards.sort(() => Math.random() - 0.5);
            };

            onMounted(() => {playerName.value = localStorage.getItem('player') || 'Visitante'; startTimer(); loadGame();
            });

            //retorna para o template
            return {
                playerName,
                timer,
                score,
                isPaused,
                shuffledCards,
                pauseGame,
                handleCardClick 
            };
        }
    }

</script>

<style scoped>
    main {
        display: flex;
        flex-direction: column;
        width: 100%;
        background-image: url('../assets/images/bg.png');   
        background-color: rgba(0, 0, 0, 0.5);
        background-blend-mode: overlay;
        background-size: cover;
        min-height: 100vh;
        align-items: center;
        justify-content: center;
        padding: 20px 20px 50px;
    }

    main.is-paused::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.4); /* Preto translúcido */
        z-index: 10; /* Garante que fique acima dos elementos do jogo */
        pointer-events: none; /* Permite interações (embora você já as bloqueie no JS) */
    }   

    header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        background-color: rgba(255, 255, 255, 0.8);
        font-size: 1.2em;
        width: 100%;
        max-width: 800px;
        padding: 30px;
        margin: 0 0 30px;
        border-radius: 5px;
    }

    .grid {
        display: grid;
        grid-template-columns: repeat(7, 1fr);
        gap: 15px;
        width: 100%;
        max-width: 1200px;
        margin: 0 auto;
    }

    .card {
        aspect-ratio: 3/4;
        width: 100%;
        border-radius: 5px;
        position: relative;
        transition: all 400ms ease;
        transform-style: preserve-3d;
        background-color: #ccc;
        cursor: pointer;
    }

    .face {
        width: 100%;
        height: 100%;
        position: absolute;
        background-size: cover;
        background-position: center;
        border: 5px solid #bee48f;
        border-radius: 5px;
        transition: all 400ms ease;
    }

    .front {
        transform: rotateY(180deg);
        backface-visibility: hidden;
    }

    .back {
        background-image: url('../assets/images/back.png');
        backface-visibility: hidden;
    }

    .reveal-card {
        transform: rotateY(180deg);
    }

    .disabled-card {
    /*filter: saturate(0);
    opacity: 0.5;*/
    cursor: default;
    }

    .disabled-card .front {
        filter: grayscale(100%);
        opacity: 0.6;
    }

    @media screen and (max-width:920px) {
        .grid {
            grid-template-columns: repeat(5, 1fr);
        }
    }
</style> 