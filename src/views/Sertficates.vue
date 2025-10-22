<template>
  <div class="titles" style="padding-left:2rem">
    <h2>Sertificates</h2>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Fugit, voluptatibus!</p>
  </div>

  <div class="titles search">
    <input type="text" placeholder="Search">
    <input type="text" placeholder="Filter Achievements ...">
  </div>
  

  <div class="cards rounded-lg p-4 shadow hover:shadow-lg transition items-stretch">
    <!-- sertif SOMEAH-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-someah.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Sertifikat Web Development with PHP Laravel & Get your International Certification</h4>
        <p>PT. Someah Kreatif Nusantara</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif Kepesertaan-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-MSIB.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Sertifikat Kepesertaan Studi Independen Bersertifikat Angkatan 7</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif oracle-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-dbms.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif revou-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-revou-introSE.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif harisenin-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-harisenin-fs.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif be dibimbing-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-dibimbing-be.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif fe dibimbing-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-dibimbing.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif ibm credly-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-ibm-credly.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif ibm AISD-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-ibm-AISD.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    
    <!-- sertif-ibm-codegeneration-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-ibm-codegeneration.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
    <!-- sertif ibm granite model-->
    <div class="card flex flex-col justify-between">
      <img src="../assets/assets/sertificates/sertif-ibm-granitemodel.jpg">
      <div class="informations">
        <h4 class="description text-gray-600 mb-3">Final Project MSIB (Magang & Studi Independen Bersertifikat)</h4>
        <p>Kampus Merdeka</p>
        <p>December 2024</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
  .search{
    padding:0 2rem;
    display: flex;
    justify-content: space-between;
    
  }

  .search input{
    padding:1rem;
    width: 300px;
    border: 1px solid #aaa;
    border-radius: 5px;
    outline: none;
    color:white;
    background-color: transparent;
  }

  .card .informations{
    padding:0 0.75rem;
    height: 100%;
    display: flex;
    flex-direction: column;
    gap:5px;
  }

  .card img{
    border-radius: 8px;
  }
</style>