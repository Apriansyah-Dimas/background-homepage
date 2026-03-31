# BackgroundTemplate

Komponen template background animasi grid dengan efek gelombang.

## Instalasi

Background template sudah tersedia di:
```
components/BackgroundTemplate.tsx
```

## Penggunaan Dasar

```tsx
import BackgroundTemplate from '@/components/BackgroundTemplate';

export default function Page() {
  return (
    <main>
      <BackgroundTemplate />
      {/* Konten lainnya */}
    </main>
  );
}
```

## Props

| Props | Tipe | Default | Deskripsi |
|-------|------|---------|-----------|
| `gridSize` | `number` | `50` | Jarak antar grid |
| `lineColor` | `{ r: number, g: number, b: number }` | `{ r: 0, g: 0, b: 0 }` | Warna garis (RGB) |
| `waveSpeed` | `number` | `0.5` | Kecepatan animasi gelombang |
| `dotIntensity` | `number` | `1` | Intensitas dots pada intersection |
| `enabled` | `boolean` | `true` | Aktif/nonaktifkan background |

## Contoh Penggunaan

### 1. Default (Hitam di atas putih)
```tsx
<BackgroundTemplate />
```

### 2. Dengan kustomisasi warna
```tsx
// Garis biru
<BackgroundTemplate 
  lineColor={{ r: 99, g: 101, b: 185 }}
/>
```

### 3. Grid lebih rapat & animasi lebih cepat
```tsx
<BackgroundTemplate 
  gridSize={30}
  waveSpeed={1.5}
  dotIntensity={0.5}
/>
```

### 4. Nonaktifkan pada kondisi tertentu
```tsx
<BackgroundTemplate enabled={isLoggedIn} />
```

## Catatan

- Background secara otomatis nonaktif pada mobile (width <= 768px)
- Menggunakan `fixed` positioning sehingga tidak mempengaruhi layout
- Layer z-index adalah 0 (paling belakang)