<script setup lang="ts">
import { ref } from 'vue';
import { useProductStore } from '@/stores/productStore';


interface Producto {
  nombre: string;
  precio: number;
  stock: number;
}


const productStore = useProductStore();


const formulario = ref<Producto>({
  nombre: '',
  precio: 0,
  stock: 0
});


const enviarFormulario = () => {
  // Validamos que el stock sea mayor a 0
  if (formulario.value.stock <= 0) {
    alert("El stock debe ser mayor a 0.");
    return;
  }

  productStore.guardarProducto({ ...formulario.value });

  
  formulario.value = {
    nombre: '',
    precio: 0,
    stock: 0
  };

  alert("¡Producto registrado con éxito!");
};
</script>

<template>
  <div class="container mt-4">
    <h2 class="mb-3">Registrar Nuevo Producto</h2>
    
    <form @submit.prevent="enviarFormulario" class="row g-3">
      
      <div class="col-12 col-md-6">
        <label for="nombre" class="form-label">Nombre del Producto</label>
        <input 
          id="nombre"
          v-model="formulario.nombre" 
          type="text" 
          class="form-control" 
          required 
        />
      </div>

      <div class="col-12 col-md-6">
        <label for="precio" class="form-label">Precio</label>
        <input 
          id="precio"
          v-model.number="formulario.precio" 
          type="number" 
          class="form-control" 
          step="0.01"
          required 
        />
      </div>

      <div class="col-12 col-md-6">
        <label for="stock" class="form-label">Stock</label>
        <input 
          id="stock"
          v-model.number="formulario.stock" 
          type="number" 
          class="form-control" 
          required 
        />
      </div>

      <div class="col-12 text-end mt-4">
        <button type="submit" class="btn btn-primary">Registrar Producto</button>
      </div>

    </form>
  </div>
</template>
