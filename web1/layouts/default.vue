<template>
    <header class = "flex flex-row w-full border-2  shadow-md">
        <div class = "basis-1/4 items-center justify-start p-2">

             <img src="/assets/images/logo.jpeg" class = "rounded-2xl w-16 h-16">
        </div>
        <div class = "basis-1/4">
        </div>
        <nav class = "basis-1/2 flex flex-row items-center justify-end px-4 gap-4">
            <NuxtLink to = "/" class = "my-out p-2 hover:bg-gray-500 hower:text-white">Home</NuxtLink>
            <NuxtLink to = "/Lab3" class = "my-auto p-2 hover:bg-gray-500 hover:text-white">Lab3</NuxtLink>
            <NuxtLink to = "#" class = "my-auto p-2 hover:bg-gray-500 hover:text-white">LogIn</NuxtLink>
            <NuxtLink to = "#"  class = "my-auto p-2 hover:bg-gray-500 hover:text-white">LogOut</NuxtLink>
        </nav>
    </header>
    <main class = "p-5 flex bg-green-100 h-screen">
        <slop />
    </main>
    
    <footer class ="flex flex-row w-full bg-pink-400 border-t-2 border-greay-400 items-center justify-center px-4 py-2 gap-4">
        <a href = "https://www.youtube.com/"><img src="assets/images/youtube.png" class = "w-16 h-16"></a>
        <a href = "https://.github.com/"><img src="assets/images/github.png" class = "w-16 h-16"></a>
        <a href = "https://www.facebook.com/"><img src="assets/images/facebook.png" class = "w-16 h-16 bg-transparent"></a>
    </footer>
</template>    
