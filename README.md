# Obsidian CLI Sync (Bash)

Un script de Bash para capturar notas rápidamente desde la terminal en Arch Linux y sincronizarlas con Google Drive, diseñado para integrarse con Obsidian.

## Dependencias

- \`rclone\` (Para sincronización con Google Drive)
- \`fzf\` (Búsqueda difusa interactiva)
- \`ripgrep\` (Búsqueda ultrarrápida de contenido)
- \`neovim\` (Editor de texto por defecto)

## Instalación

1. Asegúrate de tener configurado tu remoto en rclone como \`gdrive:Notes\`.
2. Copia el script \`note\` a un directorio en tu PATH:
   \`\`\`bash
   mkdir -p ~/.local/bin
   cp note ~/.local/bin/
   chmod +x ~/.local/bin/note
   \`\`\`
3. Asegúrate de que \`~/.local/bin\` esté en tu \`~/.bashrc\`:
   \`\`\`bash
   export PATH="$HOME/.local/bin:$PATH"
   \`\`\`

## Uso

- \`note hoy\` : Crea/abre el registro diario para vaciado mental.
- \`note "Titulo"\` : Crea una nueva nota en la Bandeja de Entrada con YAML Frontmatter.
- \`note find\` : Busca notas por título interactivamente.
- \`note search\` : Busca dentro del contenido de todas las notas.
- \`note archivar\` : Mueve diarios con más de 7 días al Archivo.
- \`note sync\` : Fuerza una sincronización bidireccional manual con Google Drive.