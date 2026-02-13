# dexnet_with_cad

# Dex-Net nedir, biz ne yapacağız?

## 1) Dex-Net (kısaca doğru tanım)
**Dex-Net (Dexterity Network)**; binlerce **CAD modelinden** (3D mesh) başlayıp,
- masada rastgele pozlar üretip,
- sentetik **depth görüntüler** ve **kavrama (grasp) adayları** çıkarıp,
- her adayı fizik/analitik bir “robustluk” metriğiyle etiketleyerek
büyük bir veri seti üretir ve bununla **GQ-CNN** adlı bir modeli eğitir.

GQ-CNN çalışma anında (inference) bir depth görüntü + grasp parametreleri verildiğinde,
“bu grasp başarılı olur mu?” olasılığını hızlıca tahmin eder. :contentReference[oaicite:0]{index=0}

> Dex-Net’in klasik hedefi: **paralel çeneli gripper ile** (two-finger) yerçekimine karşı güvenli “grasp” seçmek.  
Senin hedefin: masadaki parçayı **yan kuvvetler/torklar** altında tutacak **clamp (kelepçe)** sayısı + yer bölgeleri önermek.

---

## 2) Senin “final ürün” hedefin (benim anladığım)
Bir program istiyorsun:

1. Yeni bir `part.obj` (veya `.ply/.stl`) ekliyorsun  
2. Program CAD ortamından **depth render**(lar) alıyor (kamera yok → sanal kamera var)
3. Program “insandan hızlı” şekilde:
   - **kaç clamp** gerektiğini tahmin ediyor (2 mi 3 mü 4 mü?)
   - clamp konulabilecek **bölgeleri** (region/heatmap) öneriyor
   - opsiyonel: her öneriye bir “stabilite skoru/marjı” veriyor

---

## 3) Bizim yaklaşım: “Dex-Net tarzı” ama clamp/fixture problemine uyarlanmış
Dex-Net’i *birebir* değil, **mimarisini** kullanacağız:

- Input: CAD → sentetik depth
- Candidate generation: “grasp adayları” yerine “clamp adayları”
- Scoring: “grasp robust mu” yerine “clamp yerleşimi task wrench’lere dayanıyor mu”
- Output: en iyi clamp bölgeleri + (k sayısı)

Bu, fixturing/force-closure (wrench temelli stabilite) fikrine dayanır. :contentReference[oaicite:1]{index=1}

---

# Pipeline (MVP → v1) — adım adım

## A) Offline (Eğitim için veri üretimi)
Amaç: Modelin, depth görüntüden “iyi clamp bölgelerini” öğrenmesi.

### A1) Mesh hazırlığı (OBJ/PLY/STL)
- ölçek normalize (mm↔m tutarlı)
- merkezle/rotate et (opsiyonel)
- basit mesh temizlik (normaller, çok bozuk yüzeyleri ele)

**Çıktı:** temiz mesh

### A2) Masaya yerleştirme (stable pose)
- mesh’i “table plane” üstüne koy
- birkaç farklı stabil poz üret (rotate + yerleştir)

**Çıktı:** (mesh, pose_i)

### A3) Sanal kamera ile depth render (“SS”)
- sabit intrinsics (FOV, resolution)
- her pose için birkaç view
- depth + maske (opsiyonel normal map)

Dex-Net 2.0 da sentetik depth/point cloud ile bu şekilde eğitim verisi üretiyor. :contentReference[oaicite:2]{index=2}

**Çıktı:** depth_image(s), camera_params

### A4) Clamp aday üretimi (Candidate Generator)
Her depth görüntüden yüzlerce/binlerce clamp adayı üret:
- aday = (u, v, θ)  (2D piksel + yön)
- u,v’yi: kenar/flat yüzey bölgelerinden örnekle
- θ’yı: belli açılardan tara (örn 0..180)

**Çıktı:** clamp_candidates = {c_j}

### A5) “Label Oracle” (Etiket üretimi)  ✅ en kritik kısım
Her aday (veya aday seti) için “stabil mi?” etiketi üret.

#### MVP (hızlı, region önerir)
- basit geometrik + moment kolu + sürtünme heuristikleriyle skor
- çıktı: y ∈ [0,1] (yaklaşık stabilite)

#### v1 (daha fiziksel, daha güvenilir)
- wrench/closure tabanlı test:
  - table contact + clamp contact’ların üretebileceği wrench’ler
  - senin “task wrench set” (yan itme yönleri, max kuvvet, tork) kapsanıyor mu?

Fixture/closure literatürü burada devreye giriyor. :contentReference[oaicite:3]{index=3}

**Çıktı:** label y_j (good/bad veya margin)

### A6) Eğitim dataseti formatı
Her training sample:
- X: depth crop + (pose/θ gibi metadata)
- y: stabilite etiketi

Bu noktada GQ-CNN altyapısını kullanmak mantıklı:
GQ-CNN zaten “depth + pose → başarı olasılığı” tahmini için tasarlanmış. :contentReference[oaicite:4]{index=4}

---

## B) Training (GQ-CNN iskeleti üstünde)
Amaç: “depth crop + clamp paramı” → “stabilite skoru” öğrenmek.

- mevcut gqcnn training loop’u kullan
- sadece dataset loader + label tanımı değiştirilir
- çıktı model: `ClampQ-CNN` (adı fark etmez)

---

## C) Online (Yeni OBJ geldiğinde — senin istediğin ürün)
Amaç: Kullanıcı yeni mesh eklediğinde hızlı öneri üretmek.

### C1) Input
- `new_part.obj` + (task settings)

**Task settings (mini panel):**
- max push force (N)
- push direction set (örn her yönden yatay)
- clamp max normal force (N)
- μ_table, μ_clamp (sürtünme tahmini)

### C2) Depth render
- aynı sanal kamera ayarlarıyla birkaç view render

### C3) Candidate generation
- clamp adayları üret

### C4) Model scoring (çok hızlı)
- her adaya `ClampQ-CNN` skor verir
- top-K aday seçilir

### C5) “k clamp” seçimi (2→3→4 yükseltme)
- önce en iyi 2 clamp kombinasyonlarını dener
- eğer final check (oracle) geçmezse 3’e çıkar
- yine geçmezse 4…

> Burada CNN “hızlı filtre”, oracle “son karar” olur.  
Bu, “insandan hızlı ama yine de fiziksel tutarlı” yaklaşım.

### C6) Output
- önerilen clamp sayısı: k*
- clamp bölgeleri: heatmap / mesh üzerinde yüzey highlight
- güven skoru / margin

---

# Dex-Net ile ilişki (net farklar)
## Dex-Net’in hazır hali
- Input genelde gerçek RGB-D kamera veya sentetik depth
- Aksiyon: paralel çeneli gripper grasp (x,y,θ,depth, width)
- Label: grasp robustness (yerçekimi + belirsizliklere dayanıklılık)
- Output: “en iyi grasp” :contentReference[oaicite:5]{index=5}

## Bizim uyarlama
- Kamera yok → CAD’den sentetik depth render
- Aksiyon: clamp adayı (u,v,θ) + (isteğe bağlı normal/force limit)
- Label: **fixture/clamp stabilitesi** (yan kuvvet+tork görevine göre)
- Output: “k clamp + bölgeler”

---

# Dosya/Modül Planı (kimin ne yapacağı net olsun)
## 1) `render_depth_from_obj.py`
- OBJ yükle
- table plane’e koy
- N view depth render export

## 2) `sample_clamp_candidates.py`
- depth + mask’ten aday üret
- (u,v,θ) listesi

## 3) `label_oracle.py`
- MVP heuristik skoru (hızlı)
- v1: wrench/closure tabanlı skor (daha doğru)

## 4) `dataset_builder.py`
- (depth crop, pose/meta, label) paketle
- gqcnn’nin beklediği formatta yaz

## 5) `train_model.py`
- gqcnn training config + dataset path
- model output

## 6) `infer_clamps.py`
- yeni OBJ → depth render → aday → model skor → k seç → bölgeleri yazdır

---

# “Bu pipeline’da biz ne yapacağız?” (özet)
1) Dex-Net/GQ-CNN’in **çalışan eğitim & inference iskeletini** kullanacağız. :contentReference[oaicite:6]{index=6}  
2) Kamera yerine CAD’den **sentetik depth** üreteceğiz (Dex-Net’in yaptığı gibi). :contentReference[oaicite:7]{index=7}  
3) “Grasp etiketi” yerine “Clamp stabilitesi etiketi” üreteceğiz (fixture/closure mantığı). :contentReference[oaicite:8]{index=8}  
4) Sonuçta program, yeni OBJ’de clamp bölgelerini ve clamp sayısını insandan hızlı önerecek.

