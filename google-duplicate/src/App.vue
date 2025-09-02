<script setup lang="ts">
</script>

<template>
  

  <body class="flex flex-col items-center justify-between">
    <header class="flex justify-end px-[20px] py-[10px] w-full">
      <ul class="flex gap-[20px]">
        <li><a href="#">Gmail</a></li>
        <li><a href="#">Images</a></li>
        <li><a href="#"><img src="https://ssl.gstatic.com/gb/images/bar/al-icon.png" alt=""></a></li>
        <li><a href="#" class="signinBtn">Sign In</a></li>
      </ul> 
    </header>
    <div class="mainContent w-full flex flex-col items-center justify-center">
      <img src="../src/assets/googleImg.svg" alt="">
      <form action="submit" class="w-full flex flex-col items-center justify-center gap-[20px] mt-[20px]">
        <div class="searchbox">
          <p>search</p>
          <input type="text" name="searchMe" id="searchMe" class="w-full max-w-[688px] h-[60px] rounded-[50px] border-[1px] border-[solid] border-[#dadce0] [box-shadow:0px_3px_10px_0px_rgba(31,_31,_31,_0.08)]">
          <p>mic</p>
          <p>lens</p>
        </div>
        <div class="btnHolder flex gap-[15px] items-center justify-center w-full">
          <button>Google Search</button>
          <button>I'm Feeling Lucky</button>
        </div>
        <div class="disclaimer mt-[30px] ">
          <p>Google offered!!</p>
        </div>
      </form>
    </div>

    <footer class="flex flex-col w-full py-[10px]">
      <div class="locationing px-[10px] py-[10px]">
        <p>Mauritius</p>
      </div>
      <div class="quickLinks flex justify-between px-[10px] py-[10px]">
        <ul class="flex gap-[15px]">
          <li>
            <a href="#">About</a>
          </li>
          <li>
            <a href="#">Advertising</a>
          </li>
        </ul>
        <ul class="flex gap-[15px]">
          <li>
            <a href="#">Privacy</a>
          </li>
          <li>
            <a href="#">Terms</a>
          </li>
        </ul>
      </div>
    </footer>

  </body>
  
</template>

<style scoped>
body {
  background-color: white;
}
button { 
  max-width: 190px;
  height: 35px;
  box-shadow: 0 1px 1px rgba(0, 0, 0, .1);
  background-color: var(--color-button-bg);
  border: 1px solid var(--color-button-border);
  color: var(--color-button-text);
  padding: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 15px;
  font-family: Arial, sans-serif;
  cursor: pointer;
  transition: ease-in-out .3s;
}
button:hover {
  box-shadow: 9px 7px 9px rgba(0, 0, 0, .1);
}
p {
  color: black;
}
a {
  color: black;
}
input {
  background: transparent;
  transition: ease-in-out .3s;
}
footer {
    background: #f2f2f2;
}
.locationing {
  border-bottom: 1px solid #dadce0;
}
input:hover {
  box-shadow: 0 2px 8px 1px rgba(64, 60, 67, .24);
}
.searchbox {
  display: grid;
  grid-template-columns: 45px 1fr 45px 45px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  border-radius: 20px;

}
</style>
