# 📘 Reforzamiento JS / TS

## 🔹 Variables
JS: `let x = "hola"; x = 5; // válido`  
TS: `let x: string = "hola"; // x = 5 ❌`

## 🔹 Funciones
JS: `function add(a, b) { return a + b }`  
TS: `function add(a: number, b: number): number { return a + b }`

## 🔹 Objetos
JS: `const p = { nombre: "Ana" }`  
TS: `type P = { nombre: string }; const p: P = { nombre: "Ana" }`

## 🔹 Arrays
JS: `const arr = [1,2,"3"];`  
TS: `const arr: number[] = [1,2,3];`

## 🔹 Clases
JS: `class A { constructor(n) { this.n = n } }`  
TS: `class A { constructor(public n: string) {} }`

## 🔹 Extra TS
- **Interfaces**: `interface U { id: number; }`  
- **Genéricos**: `function id<T>(v: T): T { return v }`  

✅ **Tips**: usa `const`, evita `any`, aprovecha `async/await`, organiza con `import/export`.
