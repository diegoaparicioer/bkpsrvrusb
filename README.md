# bkpsrvrusb
Backup automatico desde servidor Linux a disco duro externo USB
#!/bin/bash

# =================================================================
# SCRIPT DE BACKUP AUTOMATIZADO - LINUX
# Objetivo: Montar disco, copiar carpetas, verificar y desmontar.
# =================================================================

# --- 1. CONFIGURACIÓN DE RUTAS ---
DISCO_FISICO="/dev/sda1"
PUNTO_MONTAJE="/mnt/externovm"
ORIGEN="/home/compartido"
FECHA=$(date +%Y%m%d)
DESTINO="$PUNTO_MONTAJE/BKP_$FECHA"

# Lista de carpetas a respaldar (separadas por espacio)
CARPETAS=("bbva" "otros_procesos" "colpatria/COLPATRIA")

echo "=========================================================="
echo " INICIANDO PROCESO DE RESPALDO: $(date '+%d-%m-%Y %H:%M:%S')"
echo "=========================================================="

# --- 2. MONTAJE DEL DISCO ---
if ! mountpoint -q "$PUNTO_MONTAJE"; then
    echo "[+] El disco no está montado. Intentando montar en $PUNTO_MONTAJE..."
    sudo mount "$DISCO_FISICO" "$PUNTO_MONTAJE"
    
    if [ $? -eq 0 ]; then
        echo "✅ Disco montado con éxito."
    else
        echo "❌ ERROR: No se pudo montar el disco. Abortando."
        exit 1
    fi
else
    echo "[!] El disco ya se encuentra montado."
fi

# --- 3. CREACIÓN DE DIRECTORIO DE DESTINO ---
echo "[+] Creando carpeta de respaldo: $DESTINO"
mkdir -p "$DESTINO"

# --- 4. EJECUCIÓN DE LA COPIA (RSYNC) ---
echo "[+] Iniciando la transferencia de archivos..."
# Usamos rsync para mayor seguridad y reporte de progreso
rsync -avhP --inplace "${CARPETAS[@]/#/$ORIGEN/}" "$DESTINO/"

if [ $? -eq 0 ]; then
    echo "✅ Copia finalizada correctamente."
else
    echo "⚠️ Hubo algunos errores durante la copia. Revisar log."
fi

# --- 5. COMPROBACIÓN DE INTEGRIDAD (COMPARACIÓN DE TAMAÑOS) ---
echo "[+] Verificando integridad de los datos..."
# Calculamos tamaño en origen y destino para comparar
TAM_ORIGEN=$(du -sb "${CARPETAS[@]/#/$ORIGEN/}" | awk '{sum+=$1} END {print sum}')
TAM_DESTINO=$(du -sb "$DESTINO" | awk '{print $1}')

if [ "$TAM_ORIGEN" -eq "$TAM_DESTINO" ]; then
    echo "✅ VERIFICACIÓN EXITOSA: Los tamaños coinciden ($TAM_DESTINO bytes)."
else
    echo "❌ ERROR DE INTEGRIDAD: Los tamaños no coinciden."
    echo "   Origen:  $TAM_ORIGEN bytes"
    echo "   Destino: $TAM_DESTINO bytes"
fi

# --- 6. DESMONTAJE SEGURO ---
echo "[+] Preparando para desmontar el disco..."
cd "$ORIGEN" || exit # Salimos del punto de montaje
sleep 3             # Esperamos a que los procesos de escritura cierren
sudo umount "$PUNTO_MONTAJE"

if [ $? -eq 0 ]; then
    echo "✅ Disco desmontado de forma segura."
    echo "=========================================================="
    echo " PROCESO COMPLETADO CON ÉXITO"
    echo "=========================================================="
else
    echo "❌ ERROR: El disco está ocupado y no se pudo desmontar."
    echo "Revisa procesos activos con: sudo fuser -mv $PUNTO_MONTAJE"
fi
