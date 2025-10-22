<template>
    <div id="container">
        <!-- ABOUT -->
        <div class="titles title_and_description">
            <h2 class="about-text">About</h2>
            <div class="about-description">
                <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Officia tempore similique et debitis laboriosam. Pariatur, aspernatur mollitia. Fuga sapiente beatae, modi exercitationem quibusdam amet ipsum alias. Consequatur, maxime repellendus ab sit voluptatem consectetur eius atque reprehenderit enim, dolore hic nesciunt rem doloribus quidem, voluptas facilis aliquam earum laborum! Dolorum enim, perspiciatis architecto quasi at natus accusamus vel animi nulla. Maiores nemo iure adipisci nulla maxime ea provident, corporis quos libero, consequuntur ipsum iusto perferendis natus minus unde, velit dicta error!</p>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Nisi facere consequatur ducimus, dignissimos perspiciatis, corporis obcaecati et voluptatibus non harum, ut reiciendis nostrum! Ab laboriosam rem fuga. Molestias deleniti corrupti earum exercitationem provident cupiditate officia aliquam voluptates laudantium non. Maiores, dolore nemo eum porro est corporis temporibus neque deleniti nulla, blanditiis provident cupiditate qui doloremque quod corrupti voluptatem, voluptate eveniet. Esse ducimus temporibus nihil incidunt deleniti excepturi laudantium consequatur et inventore quidem, aut commodi rerum, porro vel doloremque repellendus sequi sapiente animi quis consectetur? Dolorum voluptatibus, amet sint, natus nulla suscipit illum dolore labore maiores nisi eos reiciendis iste voluptate!</p>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quae quisquam placeat doloribus dolores quaerat expedita doloremque fugiat corporis modi iure reprehenderit a ratione in, neque inventore hic voluptate aliquam! Repellat accusantium delectus officia aut blanditiis quod harum dicta voluptatem tempore, vero velit laborum! Fugit, eaque? Voluptatem ipsam eius eveniet saepe dolorum ut totam fuga vero porro, nobis cum non adipisci tempore tenetur vitae veniam asperiores cumque fugit obcaecati odit velit maxime alias nulla neque? Doloribus quibusdam sunt corrupti assumenda sapiente tempore quis omnis, temporibus facere dolore quae rem consequuntur tenetur dignissimos nihil? Hic eligendi harum suscipit esse quibusdam aut maxime vitae quos ipsam repellat. Est quae aperiam deleniti numquam cum, sed et commodi tenetur debitis eum rerum fugit, neque repellat.</p>
            </div>
        </div>

        <!-- <div class="title_and_description"> -->
            <hr>
        <!-- </div> -->

        <!-- CAREER -->
        <div class="title_and_description">
            <div class="career">
                <h2 class="career-text">Career</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vitae, atque!</p>
            </div>

            <div class="boxes">
                <!-- box 1 -->
                <div class="box">
                    <div class="inner-box">
                        <img src="../assets/assets/companies/someah-logo.jpg" alt="" class="company-logo">
                        <div class="company-about">
                            <h3>Web Developement using PHP Laravel and Get Your International Certification</h3>
                            <p>PT. Someah Kreatif Nusantara - Bandung, Indonesia ID</p>
                            <div class="information">
                                <p>Aug 2024 - Dec 2024 </p>
                                <p>&#9679;</p>
                                <p>5 Months </p>
                                <p>&#9679;</p>
                                <p>Internship</p>
                                <p>&#9679;</p>
                                <p>Remote </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- EDUCATION -->
        <div class="title_and_description">
            <div class="career">
                <h2 class="career-text">Education</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vitae, atque!</p>
            </div>

            <div class="boxes">
                <!-- box 1 -->
                <div class="box">
                    <div class="inner-box">
                        <img src="../assets/assets/companies/usb-logo.jpg" alt="" class="company-logo">
                        <div class="company-about">
                            <h3>Informatics Engineering</h3>
                            <p>Universitas Sangga Buana YPKP - Bandung, Indonesia ID</p>
                            <div class="information">
                                <p>Sept 2022 - Present </p>
                                <p>&#9679;</p>
                                <p>Third Year </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
    #container{
        /* background-color: gray; */
        display: flex;
        flex-direction: column;
        gap:2em;
    }

    .title_and_description{
        display: flex;
        flex-direction: column;
        gap:2rem;
        margin-bottom: 3rem;
    }

    .about-description{
        display: flex;
        flex-direction: column;
        gap:1rem;
        text-align: justify;
    }

    hr{
        opacity: 0.7;
        border: none;
        height: 1px;
        background-color: #aaa;
    }

    .boxes{
        display: flex;
        flex-direction: column;
        gap:1rem;
        
    }

    .boxes .box{
        border-radius: 12px;
        /* padding: 5px 0; */
        border: 1px solid #555;
        padding:1rem;
        background-color: #222;
    }


    .boxes .box .inner-box{
        display: flex;
        gap:3rem;   
        border-radius: 12px;
        
    }

    .boxes .box .company-logo{
        object-fit: cover;
        border-radius: 12px;
        width: 90px;
        height: 90px;
    }

    .boxes .box .company-about{
        display: flex;
        flex-direction: column;
    }

    .boxes .box .information{
        display: flex;
        gap:1rem;
    }

    p{
        color:#aaa;
    }
</style>