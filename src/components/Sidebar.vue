<script setup>
    import Footer from '../components/Footer.vue';
</script>

<template>
    <aside class="flex flex-col min-h-screen">

        <!-- header -->
        <header>
            <img src="../assets/assets/profile/foto-ibn.png" class="rounded-full">
            <div id="header-titles">
                <div class="my-name">
                    <h2>Ibnu Bachdar</h2>
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
                        <path fill-rule="evenodd" d="M8.603 3.799A4.49 4.49 0 0 1 12 2.25c1.357 0 2.573.6 3.397 1.549a4.49 4.49 0 0 1 3.498 1.307 4.491 4.491 0 0 1 1.307 3.497A4.49 4.49 0 0 1 21.75 12a4.49 4.49 0 0 1-1.549 3.397 4.491 4.491 0 0 1-1.307 3.497 4.491 4.491 0 0 1-3.497 1.307A4.49 4.49 0 0 1 12 21.75a4.49 4.49 0 0 1-3.397-1.549 4.49 4.49 0 0 1-3.498-1.306 4.491 4.491 0 0 1-1.307-3.498A4.49 4.49 0 0 1 2.25 12c0-1.357.6-2.573 1.549-3.397a4.49 4.49 0 0 1 1.307-3.497 4.49 4.49 0 0 1 3.497-1.307Zm7.007 6.387a.75.75 0 1 0-1.22-.872l-3.236 4.53L9.53 12.22a.75.75 0 0 0-1.06 1.06l2.25 2.25a.75.75 0 0 0 1.14-.094l3.75-5.25Z" clip-rule="evenodd" />
                    </svg>
                </div>
                <p>@devpul</p>
            </div>
            <div class="links">
                <a href="" id="hire-me">Hire me</a>

                <div class="buttons">
                    <a class="button" href="">🍧</a>
                    <a class="button" href="">🍧</a>
                </div>
            </div>
        </header>

        <!-- navbar -->
        <nav class="flex flex-col">
            <a href="/" class="btn-group">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M11.47 3.841a.75.75 0 0 1 1.06 0l8.69 8.69a.75.75 0 1 0 1.06-1.061l-8.689-8.69a2.25 2.25 0 0 0-3.182 0l-8.69 8.69a.75.75 0 1 0 1.061 1.06l8.69-8.689Z" />
                    <path d="m12 5.432 8.159 8.159c.03.03.06.058.091.086v6.198c0 1.035-.84 1.875-1.875 1.875H15a.75.75 0 0 1-.75-.75v-4.5a.75.75 0 0 0-.75-.75h-3a.75.75 0 0 0-.75.75V21a.75.75 0 0 1-.75.75H5.625a1.875 1.875 0 0 1-1.875-1.875v-6.198a2.29 2.29 0 0 0 .091-.086L12 5.432Z" />
                </svg>
                <span>Home</span>
            </a>
            <a href="/about" class="btn-group">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="size-6">
                    <path fill-rule="evenodd" d="M7.5 6a4.5 4.5 0 1 1 9 0 4.5 4.5 0 0 1-9 0ZM3.751 20.105a8.25 8.25 0 0 1 16.498 0 .75.75 0 0 1-.437.695A18.683 18.683 0 0 1 12 22.5c-2.786 0-5.433-.608-7.812-1.7a.75.75 0 0 1-.437-.695Z" clip-rule="evenodd" />
                </svg>
                <span>About</span>
            </a>
            <a href="/sertificates" class="btn-group">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="size-6">
                    <path d="M11.7 2.805a.75.75 0 0 1 .6 0A60.65 60.65 0 0 1 22.83 8.72a.75.75 0 0 1-.231 1.337 49.948 49.948 0 0 0-9.902 3.912l-.003.002c-.114.06-.227.119-.34.18a.75.75 0 0 1-.707 0A50.88 50.88 0 0 0 7.5 12.173v-.224c0-.131.067-.248.172-.311a54.615 54.615 0 0 1 4.653-2.52.75.75 0 0 0-.65-1.352 56.123 56.123 0 0 0-4.78 2.589 1.858 1.858 0 0 0-.859 1.228 49.803 49.803 0 0 0-4.634-1.527.75.75 0 0 1-.231-1.337A60.653 60.653 0 0 1 11.7 2.805Z" />
                    <path d="M13.06 15.473a48.45 48.45 0 0 1 7.666-3.282c.134 1.414.22 2.843.255 4.284a.75.75 0 0 1-.46.711 47.87 47.87 0 0 0-8.105 4.342.75.75 0 0 1-.832 0 47.87 47.87 0 0 0-8.104-4.342.75.75 0 0 1-.461-.71c.035-1.442.121-2.87.255-4.286.921.304 1.83.634 2.726.99v1.27a1.5 1.5 0 0 0-.14 2.508c-.09.38-.222.753-.397 1.11.452.213.901.434 1.346.66a6.727 6.727 0 0 0 .551-1.607 1.5 1.5 0 0 0 .14-2.67v-.645a48.549 48.549 0 0 1 3.44 1.667 2.25 2.25 0 0 0 2.12 0Z" />
                    <path d="M4.462 19.462c.42-.419.753-.89 1-1.395.453.214.902.435 1.347.662a6.742 6.742 0 0 1-1.286 1.794.75.75 0 0 1-1.06-1.06Z" />
                </svg>
                <span>Achievements</span>
            </a>
            <a href="/projects" class="btn-group">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="size-6">
                    <path fill-rule="evenodd" d="M7.502 6h7.128A3.375 3.375 0 0 1 18 9.375v9.375a3 3 0 0 0 3-3V6.108c0-1.505-1.125-2.811-2.664-2.94a48.972 48.972 0 0 0-.673-.05A3 3 0 0 0 15 1.5h-1.5a3 3 0 0 0-2.663 1.618c-.225.015-.45.032-.673.05C8.662 3.295 7.554 4.542 7.502 6ZM13.5 3A1.5 1.5 0 0 0 12 4.5h4.5A1.5 1.5 0 0 0 15 3h-1.5Z" clip-rule="evenodd" />
                    <path fill-rule="evenodd" d="M3 9.375C3 8.339 3.84 7.5 4.875 7.5h9.75c1.036 0 1.875.84 1.875 1.875v11.25c0 1.035-.84 1.875-1.875 1.875h-9.75A1.875 1.875 0 0 1 3 20.625V9.375Zm9.586 4.594a.75.75 0 0 0-1.172-.938l-2.476 3.096-.908-.907a.75.75 0 0 0-1.06 1.06l1.5 1.5a.75.75 0 0 0 1.116-.062l3-3.75Z" clip-rule="evenodd" />
                </svg>
                <span>Projects</span>
            </a>
            <a href="/contact" class="btn-group">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="size-6">
                    <path fill-rule="evenodd" d="M5.337 21.718a6.707 6.707 0 0 1-.533-.074.75.75 0 0 1-.44-1.223 3.73 3.73 0 0 0 .814-1.686c.023-.115-.022-.317-.254-.543C3.274 16.587 2.25 14.41 2.25 12c0-5.03 4.428-9 9.75-9s9.75 3.97 9.75 9c0 5.03-4.428 9-9.75 9-.833 0-1.643-.097-2.417-.279a6.721 6.721 0 0 1-4.246.997Z" clip-rule="evenodd" />
                </svg>
                <span>Contact</span>
            </a>
        </nav>

        <!-- footer -->
        <Footer />
    </aside>
</template>


<style scoped>
    aside{
        position: sticky;
        padding-left:5rem;
        padding-right: 3rem;
        top: 0;
        background-color: #111;
        width: 300px;
    }

    .my-name{
        display: flex;
        align-items: center;
        gap:1rem;
    }

    .my-name h2{
        font-size: 1.5rem;
        font-weight: 700;
    }

    .my-name svg{
        color: #0095F6;
        width:30px ;
        height: 30px;
    }

    nav svg{
        color:white;
        width:25px ;
        height: 25px;
        padding-right: 2rem;
    }

    .btn-group{
        display: flex;
        gap:5px;
    }

    header{
        padding-top: 3rem;
        padding-bottom: 2rem;
    }

    header #header-titles{
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin-top: 1rem;
    }

    header .links{
        margin-top: 1.2rem;
        display: flex;
        align-items: center;
        justify-content: space-between;
    }

    header .buttons{
        display: flex;
        gap:8px;
        justify-content: space-between;
    }

    header .buttons .button, header #hire-me{
        border-radius: 20px;
        border:1px solid #666;
        padding: 0.7rem 1.5rem;
        display: inline-block;
    }

    header img{
        width: 130px;
        height: 130px;
        border: 1px solid white;
        object-fit: cover;
        object-position: top;
    }

    nav{
        padding-top: 2rem;
        padding-bottom: 2rem;
        gap:0.5rem;
        font-size: 1.2rem;
        border-top: 1px solid #999;
        border-bottom: 1px solid #999;
    }   

    nav a{
        text-decoration: none;
        color: white;
        padding: 1rem 1rem;
        border-radius: 5px;
        font-size: 1.15rem;
        display: flex;
        align-items: center;
    }


    nav a:hover{
        background-color: #333;
    }


    @media only screen and (max-width: 1600px){
        aside{
            width: 250px;
            padding-left:2rem;
            padding-right: 2rem;
        }
    }
</style>