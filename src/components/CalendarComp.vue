<script setup>
import { computed, ref } from 'vue';
    const {selectedDate, langs=['ru', 'en']} = defineProps({
        selectedDate: {
            type: String,
            requared: false
        },
        langs: {
            type: Array[String],
            requared: false
        },
    })
    const emit = defineEmits(['selectDate'])

    const curRenderDate = ref(selectedDate ? new Date(selectedDate) : new Date())
    const curDate = ref(`${curRenderDate.value.getFullYear()}-${curRenderDate.value.getMonth()}-${curRenderDate.value.getDate()}`)
    const activeLang = ref(langs[0]);

    const weekDaysByLang = (() => {
        const weekendIndex = [0,6]
        const data = {};
        langs.forEach( lang => {
            const date = new Date(1973,0,1)
            data[lang] = []
            for (let i = 0; i < 7; i+=1) {
                const weekday = date.toLocaleDateString(lang,{weekday:'short'})
                const dayNumber = date.getDay()
                data[lang].push({
                    name: weekday[0].toUpperCase() + weekday.slice(1),
                    isWeekend: weekendIndex.includes( dayNumber ),
                    index: dayNumber
                })
                date.setDate(date.getDate()+1)
            }
        } );
        return data
    })()
    const daysWeek = computed( () => weekDaysByLang[ activeLang.value ] )

    const getDaysMonth = () => {
        const month = curRenderDate.value.getMonth()
        const year = curRenderDate.value.getFullYear()
        const date = new Date( year, month, 1 )
        const end = new Date( year, month + 1, 0 )
        const days = [];
        const firstDayWeekNumber = date.getDay()
        const idx = daysWeek.value.findIndex( d => d.index === firstDayWeekNumber );
        const weekendNumbers = daysWeek.value.filter( d => d.isWeekend ).map( d => d.index );

        if(idx > 0) {
            for (let i = 0; i < idx; i+=1) {
                days.push({})
            }
        }
        
        while( date <= end ) {
            const day = date.getDate()
            const fullDate = `${year}-${month}-${day}`
            const isWeekend = weekendNumbers.includes(date.getDay())
            days.push({day, month, year, fullDate, isWeekend, isSelected: curDate.value === fullDate });
            date.setDate(date.getDate() + 1);
        }
        return days;
    }
    const days = ref( getDaysMonth() )

    const getMonthYearRender = () => {
        const monthName = curRenderDate.value.toLocaleDateString( activeLang.value, {month:'short'} )
        return `${monthName[0].toUpperCase()}${monthName.slice(1)} ${curRenderDate.value.getFullYear()}`
    }
    const monthYearRender = ref( getMonthYearRender() )

    const onPrevMonth = () => {
        curRenderDate.value.setMonth( curRenderDate.value.getMonth() - 1 )
        monthYearRender.value = getMonthYearRender()
        days.value = getDaysMonth()
    }

    const onNextMonth = () => {
        curRenderDate.value.setMonth( curRenderDate.value.getMonth() + 1 )
        monthYearRender.value = getMonthYearRender()
        days.value = getDaysMonth()
    }

    const onSelectLang = () => {
        monthYearRender.value = getMonthYearRender()
        days.value = getDaysMonth()
    }

    const onSelectDay = (date) => {
        emit('selectDate', date)
        curDate.value = date
        days.value.forEach(day => day.isSelected = day.fullDate === date)
    }
</script>

<template>
    <div class="calendar-contaier">
        <div class="lang-container">
            <select @change="onSelectLang" v-model="activeLang">
                <option v-for="lang in langs" :key="lang" :value="lang">{{ lang }}</option>
            </select>
        </div>
        <div class="month-year-container">
            <button @click="onPrevMonth">&#9668;</button>
            <span>{{ monthYearRender }}</span>
            <button @click="onNextMonth">&#9658;</button>
        </div>
        <div class="week-container">
            <span 
                v-for="(dayWeek, index) in daysWeek" 
                :key="index" 
                :class="{ weekend :dayWeek.isWeekend }"
            >
                {{ dayWeek.name }}
            </span>
        </div>
        
        <div class="days-container">
            <span 
                v-for="data in days" 
                :key="data.fullDate"
                :class="{selected: data.isSelected, weekend: data.isWeekend, day: true}"
                @click="onSelectDay(data.fullDate)"
            >
                {{ data.day }}
            </span>
        </div>
    </div>
</template>

<style scoped lang="scss">
    span {
        cursor: default;

        &.weekend {
            color: rgba(255, 0, 0, 0.712);
            font-weight: bold;
        }
    }

    button {
        cursor: pointer;
    }

    select {
        width: 40px;
        height: 20px;
        border-radius: 4px;
    }

    .calendar-contaier {
        width: 280px;
        border: solid 1px lightgrey;
        padding: 5px 10px;
    }

    .lang-container {
        display: flex;
        align-self: end;
        flex-direction: row;
        justify-content: flex-end;
        gap: 10px;

        button {
            border-radius: 10px;
            border: 0;
            &.active {
                color:white;
                background-color: red;
                box-shadow: 3px 2px 1px rgba(0, 0, 0, 0.11);
            }
        }
    }

    .month-year-container {
        display: flex;
        flex-direction: row;
        align-content: center;
        justify-content: space-between;
        margin: 10px 5px;
    }
    
    .week-container {
        display: grid;
        grid-template-columns: repeat(7, 1fr);  
        column-gap: 5px;
        justify-items: center;
        margin: 10px 0;
        background-color: rgba(211, 211, 211, 0.61);
    }

    .days-container {
        margin: 10px 0;
        display: grid;  
        grid-template-columns: repeat(7, 1fr);  
        grid-template-rows: auto;
        column-gap: 5px;
        row-gap: 10px;
        justify-items: center;

        span {
            border: 1px solid rgba(255, 255, 255, 0);
            width: 22px;
            height: 22px;
            cursor: pointer;
            text-align: center;
            align-content: center;
            border-radius: 10px;

            &:hover {
                 background-color: rgba(255, 0, 0, 0.13);
            }

            &.selected {
                border: 1px solid red;
            }
        }
    }
</style>