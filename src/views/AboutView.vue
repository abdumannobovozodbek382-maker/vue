<template>
  <div class="bg-[#232323] w-[100%] h-[100%]">
    <nav class="">
      <div class="flex items-center justify-between m-auto w-[1440px] h-[72px]">
        <div class="flex items-center">
          <img src="/public/Снимок экрана 2026-02-05 140432.png" alt="" />
          <button
            class="bg-[#fedd00] py-[10px] px-[20px] ml-[20px] text-[#000] rounded-[15px] font-bold"
          >
            Каталог
          </button>
        </div>
        <div>
          <i
            class="bi bi-search border-l-[2px] h-[40px] border-t-[2px] border-b-[2px] p-[9px] rounded-l-[10px] w-[40px] border-[#fedd00]"
          ></i>
          <input
            class="w-[582px] bg-[#232323] border-t-[2px] border-r-[2px] border-b-[2px] border-[#fedd00] h-[43px] rounded-r-[10px] pl-[10px] border-l-none mr-[px]"
            type="text"
            placeholder="Найти товары"
          />
        </div>
        <div class="flex items-center">
          <div class="">
            <div
              class="bg-[#fff] text-[#000] w-[83px] h-[24px] rounded-[10px] content-center mt-[15px]"
            >
              <span class="font-bold">Призы</span>
            </div>
            <span class="text-[12px] text-[#f8f7f58a]">Колесо призов</span>
          </div>
          <div class="w-[42px] h-[43px] ml-[20px]">
            <i class="bi bi-dash-square-fill text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
            <span class="text-[12px] text-[#f8f7f58a]">Заказы</span>
          </div>

          <div class="w-[42px] h-[43px] ml-[20px] mt-[15px] mr-[30px]">
            <i class="fa-solid fa-heart text-[#f8f7f58a] text-[24px] ml-[15px]"></i>
            <span class="text-[12px] text-[#f8f7f58a] mr-[30px]">Избранное</span>
          </div>

          <div class="w-[42px] h-[43px] ml-[20px] mt-[15px]">
            <i class="fa-solid fa-bag-shopping text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
            <span class="text-[12px] text-[#f8f7f58a]">Корзина</span>
          </div>

          <div class="w-[42px] h-[43px] ml-[20px] mt-[15px]">
            <i class="fa-solid fa-globe text-[#f8f7f58a] text-[24px] ml-[5px]"></i>
            <span class="text-[12px] text-[#f8f7f58a]">Русский</span>
          </div>
          <button
            class="text-[16px] bg-[#f8f7f51f] text-[#f8f7f5] ml-[20px] mt-[15px] px-[15px] py-[10px] rounded-[10px]"
          >
            Войти
          </button>
        </div>
      </div>
    </nav>

    <nav class="flex items-center justify-between w-[1440px] mt-[10px] m-auto">
      <div class="">
        <a
          class="bg-[#f4731d] py-[5px] px-[10px] rounded-[10px] text-[#eaf020] p-[15px] font-bold text-[14px]"
          href="#"
          >Все хиты</a
        >
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Korzinka</a>
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Global</a>
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Одежда</a>
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#"
          >Товары для дома</a
        >
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Красота</a>
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#"
          >Бытовая техника</a
        >
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#"
          >Электроника</a
        >
        <a class="p-[15px] font-bold dark:md:hover:text-red-600 text-[14px]" href="#">Автотовары</a>
      </div>
      <div>
        <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold"
          >Продавайте на Market</span
        >
        <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold"></span>
        <span class="p-[10px] dark:md:hover:text-red-600 text-[14px] font-bold"
          >Ташкент • Укажите адрес</span
        >
      </div>
    </nav>

    <nav class="flex items-center justify-between w-[1440px] m-auto">
      <div class="mt-[40px] pt-[4px] pb-[2px]">
        <span class="text-[14px] text-[#f8f7f58a]">Электроника-</span>
        <span class="text-[14px] text-[#f8f7f58a]">Наушники и аудиотехника-</span>
        <span class="text-[14px] text-[#f8f7f58a]">Портативная акустика-</span>
        <span class="text-[14px] text-[#f8f7f58a]">Портативная акустика Sing-e</span>
      </div>
      <div class="flex items-center mt-[40px] pt-[4px] pb-[2px]">
        <div class="p-[20px]">
          <i class="fa-solid fa-link text-[16px] mr-[5px]"></i>
          <span>Сравнить</span>
        </div>
        <div class="p-[20px]">
          <i class="fa-regular fa-heart text-[16px] mr-[5px]"></i>
          <span>Сравнить</span>
        </div>
        <div class="p-[20px]">
          <i class="fa-solid fa-share text-[16px] mr-[5px]"></i>
          <span>Сравнить</span>
        </div>
      </div>
    </nav>

    <div>
      <div class="flex m-auto w-[1440px]">
        <div>
          <div class="flex ">
            <div class="mr-[40px]">
              <img
                class="w-[100px] h-[133px] mb-[5px] rounded-[10px]"
                src="/public/mm.webp"
                alt=""
              />
              <img
                class="w-[100px] h-[133px] mb-[5px] rounded-[10px]"
                src="/public/or.webp"
                alt=""
              />
              <img
                class="w-[100px] h-[133px] mb-[5px] rounded-[10px]"
                src="/public/or.webp"
                alt=""
              />
              <img
                class="w-[100px] h-[133px] mb-[5px] rounded-[10px]"
                src="/public/or.webp"
                alt=""
              />
            </div>
            <div>
              <img class="w-[440px] h-[550px] rounded-[20px]" src="/public/mm.webp" alt="" />
            </div>
          </div>
        </div>

        <div class="w-[400px h-[634px]">
          <div class="w-[400px] h-[634px] ml-[50px]">
            <div class="flex text-[21px]">
              <span class="font-bold"
                >HAYOTI> Духи мужские, духи Ard Al Zaafaran Hayaati 100 мл</span
              >
            </div>

            <div class="flex itmes-center mt-[5px] mb-[12px]">
              <div>
                <i class="fa-solid fa-star text-[10px] text-yellow-600"></i>
                <i class="fa-solid fa-star text-[10px] text-yellow-600"></i>
                <i class="fa-solid fa-star text-[10px] text-yellow-600"></i>
                <i class="fa-solid fa-star text-[10px] text-yellow-600"></i>
                <i class="fa-solid fa-star text-[10px] text-yellow-600"></i>
              </div>
              <div>
                <span class="ml-[4px] text-[14px] text-[#f8f7f58a]">5.0 (1) ·  1 купили</span>
              </div>
            </div>
            <div>
              <div class="">
                <span class="text-[14px] text-[#f8f7f58a]">Артикул Market _________ </span>
                <span class="text-[14px] font-bold">4809360267</span>
              </div>
              <div class="">
                <span class="text-[14px] text-[#f8f7f58a]">Объем флакона _________ </span>
                <span class="text-[14px] font-bold text-[#739efa]">100 мл</span>
              </div>

              <div class="">
                <span class="text-[14px] text-[#f8f7f58a]">Вес _______________________ </span>
                <span class="text-[14px] font-bold">400 г</span>
              </div>
              <div class="">
                <span class="text-[14px] text-[#f8f7f58a]">Тип _______________________ </span>
                <span class="text-[14px] font-bold text-[#739efa]">духи</span>
              </div>
              <div class="">
                <span class="text-[14px] text-[#f8f7f58a]">Пол _______________________ </span>
                <span class="text-[14px] font-bold text-[#739efa]">мужской</span>
              </div>
              <div>
                <span class="text-[14px] font-bold"
                  >Все характеристики<i class="fa-solid fa-chevron-right text-[14px]"></i
                ></span>
              </div>
            </div>
          </div>
        </div>

        <div>
          <div>
            <div class="w-[360px ] h-[123px] bg-[#3d3c3a] pt-[12px] pr-[16px] pb-[16px] pl-[16px] mb-[12px] rounded-[20px] ml-[50px]">
              <div>
                <span class="text-[#f5523a] text-[28px] font-bold">230 000сум</span><span class="text-[#232323]">_</span>
                <span class="text-[17px] text-[#f8f7f58a] font-bold">700 000сум–67%</span>
              </div>

              <div class="flex itmes-center ">
                <div class="bg-[#f8f7f51f] py-[15px] px-[25px] w-[161px] h-[56px] rounded-[15px]">
                  <span class="mt-[100px]">Купить сейчас</span>
                </div>
                <div class="bg-[#ffdd00] py-[15px] px-[35px] text-[#000]  ml-[10px] w-[161px] h-[56px] rounded-[15px]">
                  <span>В корзину</span>
                </div>
              </div>
            </div>

            <div class="w-[360px] h-[213px] bg-[#3d3c3a] rounded-[20px] pt-[14px] pr-[16px] pb-[12px] pl-[16px] ml-[50px] mb-[12px]"  >
              <span class="font-bold text-[17px]"  > Доставка Маркета</span>
              <div class="flex  itmes-center">
                <div class="w-[8px]  h-[8px] bg-[#0fb3fa] rounded-[50px] mt-[8px] mr-[5px]"></div>  <span class="text-[14px] font-bold">12 фев</span><span class="text-[#9e9b98] text-[14px]">, по клику  0 сум</span>
              </div>
              <div class="text-[#9e9b98] ml-[15px]">
                <span>Ташкент</span><br>
                <span>15-30 мин. курьером в удобный момент</span>
              </div>
                <div class="flex  itmes-center">
                <div class="w-[8px]  h-[8px] bg-[#ffffff33] rounded-[50px] mt-[8px] mr-[5px]"></div>  <span class="text-[14px] font-bold">12 фев</span><span class="text-[#9e9b98] text-[14px]">, по клику  0 сум</span>
              </div>
              <div class="text-[#9e9b98] ml-[15px]">
                <span>Ташкент</span><br>
              
              </div>
              <hr class="text-[#232323]">
              <div class="flex itmes-center mt-[20px]">
                <img class="text-[24px]" src="/public/tochka.png" alt="">
                <div class="leading-none ml-[10px]" >
                   <span class="text-[14px] font-bold">Укажите адрес</span><br>
                   <span class="text-[12px] text-[#9e9b98] ">Уточним дату и стоимость доставки</span>
                </div> 
              </div>
            </div>

            <div class="flex itmes-center mt-[20px] w-[360px] h-[72px] bg-[#3d3c3a] rounded-[20px] pt-[14px] pr-[16px] pb-[12px] pl-[16px] ml-[50px] mb-[12px]">
              <img class="w-[40px] h-[40px] rounded-[10px]" src="/public/bbbbbbbbbbbbbb.png" alt="">
                 <div class="leading-none ml-[10px]" >
                   <span class="text-[14px] font-bold">TREND SHOPPING</span><br>
                   <span class="text-[12px] text-[#9e9b98] ">Магазин 4.3 11 оценок</span>
                   
                </div> 
                <i class="fa-regular fa-heart ml-[130px] text-[17px] text-[#9e9b98] mt-[10px]"></i>
              
            </div>
            <div class="ml-[50px]">
              <img class="w-[360px] h-[150px] rounded-[20px]" src="/public/chaynak.webp" alt="">
            </div>
            
          </div>
        </div>
      </div>
    </div>

    

    <div>
            <div class="w-[1440px] m-auto flex items-center">
                <div class="w-[240px] h-[405px] p-[5px]">
                    <router-link to="/about">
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


