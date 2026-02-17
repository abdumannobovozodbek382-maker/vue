

<template >
    <div class="bg-[#232323] w-[100%] h-[100%]">
        <nav class="">
            <div class="flex items-center justify-between m-auto w-[1440px] h-[72px]">
                <div class="flex items-center ">
                    <img src="/public/Снимок экрана 2026-02-05 140432.png" alt="">
                    <button class="bg-[#fedd00] py-[10px] px-[20px] ml-[20px] text-[#000] rounded-[15px] font-bold">Каталог</button>
                </div>
                <div> 
                    <i class="bi bi-search border-l-[2px] h-[40px]  border-t-[2px] border-b-[2px] p-[9px] rounded-l-[10px] w-[40px] border-[#fedd00]"></i>
                    <input class="w-[582px] bg-[#232323] border-t-[2px] border-r-[2px] border-b-[2px] border-[#fedd00] h-[43px] rounded-r-[10px] pl-[10px] border-l-none mr-[px]" type="text" placeholder="Найти товары" >
                </div>
                <div class="flex items-center">
                   <div class="">
                     <div class="bg-[#fff] text-[#000] w-[83px] h-[24px] rounded-[10px] content-center mt-[15px]">
                        <span class="font-bold ">Призы</span>
                    </div>
                    <span class="text-[12px] text-[#f8f7f58a]">Колесо призов</span>
                   </div>
                    <div class="w-[42px] h-[43px] ml-[20px]">
                        <i class="bi bi-dash-square-fill  text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
                        <span class="text-[12px] text-[#f8f7f58a]">Заказы</span>
                    </div>

                     <div class="w-[42px] h-[43px] ml-[20px] mt-[15px] mr-[30px]">
                        <i class="fa-solid fa-heart text-[#f8f7f58a] text-[24px] ml-[15px]"></i>
                        <span class="text-[12px] text-[#f8f7f58a] mr-[30px]" >Избранное</span>
                    </div>

                     <div class="w-[42px] h-[43px] ml-[20px]  mt-[15px] ">
                        <i class="fa-solid fa-bag-shopping text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
                        <span class="text-[12px] text-[#f8f7f58a]">Корзина</span>
                    </div>

                     <div class="w-[42px] h-[43px] ml-[20px] mt-[15px]">
                        <i class="fa-solid fa-globe text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
                        <span class="text-[12px] text-[#f8f7f58a]">Русский</span>
                    </div>
                    <button class="text-[16px] bg-[#f8f7f51f] text-[#f8f7f5] ml-[20px] mt-[15px] px-[15px] py-[10px] rounded-[10px]">Войти</button>
                </div>
            </div>
        </nav>

        <nav class="flex items-center justify-between w-[1440px]  mt-[10px] m-auto">
            <div class="">
                <a class="bg-[#f4731d] py-[5px] px-[10px] rounded-[10px] text-[#eaf020] p-[15px] font-bold  text-[14px]" href="#">Все хиты</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Korzinka</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Global</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Одежда</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Товары для дома</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Красота</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Бытовая техника</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600  text-[14px]" href="#">Электроника</a>
                <a class=" p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Автотовары</a>
            </div>
            <div>
                <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold">Продавайте на Market</span>
                <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold"></span>
                <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold">Ташкент • Укажите адрес</span>
            </div>
        </nav>

        <div class="w-[1440px] h-[400px] m-auto mt-[40px] rounded-[20px]">
            <img class="w-[1440px] h-[300px] rounded-[20px]" src="/public/ggg.png" alt="">
        </div>
        <div class="flex items-center bg-[#474747] w-[240px] h-[40px] m-auto mb-[20px] rounded-[10px]">
            <div class="bg-[#fff] text-[#000] px-[24px] py-[10px] rounded-[10px] font-bold">
                <span>Для вас</span>
            </div>
            <div>
                <span class="ml-[15px]">WOW-цены</span>
            </div>
        </div>


        <div>
            <div class="w-[1440px] m-auto flex items-center">
                <div class="w-[240px] h-[405px] p-[5px]">
                    <router-link to="/about">
                        <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/suares.webp" alt="">
                         <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">549 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                    </router-link>
                   
                </div>
                  <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/kalonka.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">400 000 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/at.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">500 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/a.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">540 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/s.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">530 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/as.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">990 000</span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
            </div>



            
            <div class="w-[1440px] m-auto flex items-center">
                <div class="w-[240px] h-[405px] p-[5px]">
                    <router-link  to="/about">
                        <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/shopak.webp" alt="">
                    </router-link>
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">549 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                  <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/kalonka.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">400 000 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[240px] h-[380px] rounded-[20px]" src="/public/re.webp" alt="">
                    
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/a.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">540 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/s.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">530 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/as.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">990 000</span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
            </div>    
            
            







                <div class="w-[1440px] m-auto flex items-center">
                <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/shopak.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">549 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/kalonka.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">400 000 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/at.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">500 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/a.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">540 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/s.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">530 094 </span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
                     <div class="w-[240px] h-[405px] p-[5px]">
                    <img class="w-[224px] h-[297px] rounded-[20px]" src="/public/as.webp" alt="">
                    <span class="text-[14px] mt-[20px]">Колонки мультимедийные 2.0 для компьютера , ноутбука </span><br>
                    <span class="text-[21px] font-bold text-[#f5523a]">990 000</span>
                    <span class="text-[17px] font-bold text-[#f5523a]">сум</span>
                </div>
            </div>







            
        </div>
    </div>
</template>
