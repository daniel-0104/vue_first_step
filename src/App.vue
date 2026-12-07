<template>
  <div>
    <!-- <h1>Hello Vue!</h1>
    <p>I am learning Vue 3.</p>
    <p>Hello {{ name }} !</p>

    <h2>Age : {{ age }}</h2>
    <p v-if="age < 13">You are a child.</p>
    <p v-else-if="age < 18">You are a teenager.</p>
    <p v-else>You are a adult.</p>
    v-show ( Better for frequent toggling & display: none )

    <button @click="increaseAge">Increase Age</button>
    <button @click="decreaseAge">Decrease Age</button>

    <hr>

    <ol>
      <li v-for="item in fruits">
        {{ item }}
      </li>
    </ol>

    <hr>

    <div v-for="product in products" :key="product.id">
      <div>
        <span>{{ product.name }}</span>
        <span>$ {{ product.price }}</span>
      </div>
      <p>Product ID : {{ product.id }}</p>
    </div>

    <hr>

    <div>
      <input type="text" v-model="username" placeholder="Enter your name">
      <p>Your name is : {{ username }}</p>
    </div>
    
    <hr> -->

    <ProductCard />

    <form @submit.prevent="saveProduct">
      <h6 class="text-center mb-3">Add Product</h6>
      <div>
        <input type="text" v-model="productName" placeholder="Enter product name">
        <div>
          <span>Price</span>
          <input type="number" v-model.number="productPrice" placeholder="Enter product price">
        </div>
        <div>
          <span>Stock</span>
          <input type="number" v-model.number="productStock" placeholder="Enter product stock" min="0">
        </div>
        <div>
          <input type="checkbox" v-model="isAvailable">
          <span>Available</span>
        </div>
        <select v-model="category">
          <option value="">Choose category</option>
          <option value="Sneaker">Sneaker</option>
          <option value="Shoe">Shoe</option>
          <option value="Clothing">Clothing</option>
        </select>
      </div>
      <div>
        <input type="file" ref="imageInput" accept="image/*" @change="previewImage">
        <div v-if="imagePreview" class="mt-3">
          <img :src="imagePreview" alt="product image" width="80" class="img-thumbnail">
        </div>
      </div>
      <div class="d-flex gap-2">
        <button type="submit" class="btn btn-success btn-sm w-50 my-3">
          {{ editingId !== null ? 'Update Product' : 'Save Product' }}
        </button>
        <button v-if="editingId !== null" type="button" @click="cancelEdit" class="btn btn-secondary btn-sm w-50 my-3">Cancel Edit</button>
      </div>
    </form>

    <hr>

    <input type="text" v-model="searchText" class="form-control mb-3" placeholder="Search product ...">
    <select v-model="selectedCategory">
      <option value="">Choose category</option>
      <option value="Sneaker">Sneaker</option>
      <option value="Shoe">Shoe</option>
      <option value="Clothing">Clothing</option>
    </select>

    <h6 class="text-center my-3">Product List ( {{ totalProducts }} )</h6>
    <p class="mb-3">Available Products ( {{ availableProducts }} )</p>
    <div v-for="productItem in filterProduct" :key="productItem.id">
      <div class="d-flex align-items-center">
        <div>
          <img :src="productItem.image" alt="product image" width="80" class="img-thumbnail">
        </div>
        <div class="ms-5">
          <h6>
            {{ productItem.name }} 
            <button @click="viewDetail(productItem)" data-bs-toggle="modal" data-bs-target="#productModal" class="btn btn-info btn-sm ms-3">View</button>
          </h6>
          <h6>$ {{ productItem.price }}</h6>
          <small>category : {{ productItem.category }}</small> <br>
          <small>stock : {{ productItem.stock }}</small>
          <p :class="productItem.status ? 'text-success' : 'text-danger'">
            {{ productItem.status ? 'Available' : 'Unavailable' }}
          </p>
        </div>
      </div>
      <div class="d-flex gap-3">
        <button @click="editProduct(productItem)" class="px-2 py-1 btn btn-primary btn-sm w-50">Edit</button>
        <button @click="deleteProduct(productItem.id)" class="px-2 py-1 btn btn-danger btn-sm w-50">Delete</button>
      </div>
      <hr>
    </div>
    <p>Total Price = $ {{ totalValue }}</p>

    <p v-if="filterProduct.length === 0" class="text-center text-secondary mb-5">
      No products found.
    </p>

    <div class="modal fade" id="productModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">Product Details</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body" v-if="selectedProduct">
            <img :src="selectedProduct.image" alt="product image" width="80" class="img-thumbnail">
            <h5>{{ selectedProduct.name }}</h5>
            <p>Price: ${{ selectedProduct.price }}</p>
            <p>Category: {{ selectedProduct.category }}</p>
            <p>
              Status: {{ selectedProduct.status ? 'Available' : 'Unavailable' }}
            </p>
          </div>

        </div>
      </div>
  </div>


  </div>
</template>


<script setup>
  import { computed, ref } from 'vue';
  import ProductCard from './components/ProductCard.vue';

  // const name = 'daniel';
  // const age = ref(17);
  // function increaseAge(){
  //     age.value++;
  // }
  // function decreaseAge(){
  //   age.value--;
  // }
  // const fruits = ['Mango', 'Apple', 'Orange' , 'Avocado'];
  // const products = [
  //   { id: 1, name: 'Nike Air Max', price: 120 },
  //   { id: 2, name: 'Adidas Superstar', price: 90 },
  //   { id: 3, name: 'Puma RS-X', price: 100 }
  // ];
  // const username = ref('');

  const productName = ref('');
  const productPrice = ref(0);
  const isAvailable = ref(false);
  const category = ref('');
  const productList = ref([]);
  const editingId = ref(null);
  const searchText = ref('');
  const selectedCategory = ref('');
  const selectedProduct = ref(null);
  const productImage = ref(null);
  const imagePreview = ref('');
  const imageInput = ref(null);
  const productStock = ref(0);

  function saveProduct() {
    if (productName.value.trim() === '') {
      alert('Please enter product name');
      return;
    }
    if (productPrice.value <= 0) {
      alert('Please enter a valid product price');
      return;
    }
    if (category.value === '') {
      alert('Please choose a category');
      return;
    }
    if (imagePreview.value === '') {
      alert('Please choose image');
      return;
    }
    if (productStock.value <= 0) {
      alert('Please enter stock number');
      return;
    }

    if (editingId.value !== null) {
      const index = productList.value.findIndex(
        product => product.id === editingId.value
      );

      productList.value[index] = {
        ...productList.value[index],
        name: productName.value,
        price: productPrice.value,
        status: isAvailable.value,
        category: category.value,
        image : imagePreview.value,
        stock : productStock.value
      };

      alert('Product updated successfully.');
    }
    else {
      productList.value.push({
        id: Date.now(),
        name: productName.value,
        price: productPrice.value,
        status: isAvailable.value,
        category: category.value,
        image : imagePreview.value,
        stock : productStock.value
      });

      alert('Product saved successfully.');
    }

    productName.value = '';
    productPrice.value = 0;
    isAvailable.value = false;
    category.value = '';
    editingId.value = null;
    productImage.value = null;
    imagePreview.value = '';
    if (imageInput.value) {
      imageInput.value.value = '';
    }
    productStock.value = 0;
  }

  const totalProducts = computed(() => {
    return productList.value.length;
  });

  const availableProducts = computed(() => {
    return productList.value.filter(product => product.status).length;
  });

  const totalValue = computed(() => {
    return productList.value.reduce((sum,product) => {
      return sum + product.price;
    },0);
  });

  const filterProduct = computed(() => {
    return productList.value.filter(product => {
      const matchText = product.name.toLowerCase().includes(searchText.value.toLowerCase());
      const matchCategory = selectedCategory.value === '' || product.category === selectedCategory.value;
      return matchText && matchCategory;
    });
  });

  function editProduct(item){
    editingId.value = item.id;
    productName.value = item.name;
    productPrice.value = item.price;
    isAvailable.value = item.status;
    category.value = item.category;
    imagePreview.value = item.image;
    productStock.value = item.stock
  }
  function deleteProduct(id){
    productList.value = productList.value.filter(
      product => product.id !== id
    );
  }
  function cancelEdit(){
    productName.value = '';
    productPrice.value = 0;
    isAvailable.value = false;
    category.value = '';
    editingId.value = null;
    productImage.value = null;
    imagePreview.value = '';
    if (imageInput.value) {
      imageInput.value.value = '';
    }
    productStock.value = 0;
  }
  function viewDetail(product){
    selectedProduct.value = product;
  }

  function previewImage(event){
    const file = event.target.files[0];
    if(file){
      productImage.value = file;
      imagePreview.value = URL.createObjectURL(file);
    }
  }
</script>