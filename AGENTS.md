# AGENTS.md — blobdev (Compañero / Blob)

Contexto que cargan los agentes (**Codex** y **Claude**) al trabajar en este repo. Es portable: viaja con el repositorio y es la fuente de verdad del proyecto. Se comparte con Mar para que retome el desarrollo con Codex/Claude.

## Qué es
- **blobdev** es el repositorio de desarrollo de **Compañero**: un life-sim / habit game móvil cuya mascota es **Blob**, una criatura virtual que evoluciona según los hábitos reales del jugador.
- Estado: **pre-producción**. Repo iniciado el 2026-07-17, sin código aún.
- **Stack: POR DEFINIR.** Se decide con Mar antes de escribir código. NO asumir ni hacer scaffolding de un stack hasta que esté confirmado en este archivo. Candidatos evaluados (referencia, no confirmados): Flutter/Dart, Supabase, Firebase Cloud Messaging, Rive (animaciones UI), Riverpod, Isar, Flame, GoRouter, RevenueCat, Codemagic.

## Equipo y roles
- **Koichi** (KoichiFumikatsu) — implementador + sugeridor técnico. **NO es el product owner.** La dirección de producto y arte viene de Mar.
- **Mar** — arte 3D (clay render en Blender, sprites pre-renderizados del Blob) + diseño y dirección. Continuará el desarrollo en este repo con Codex/Claude.

## Convenciones de trabajo (para cualquier agente en este repo)
- Idioma: español.
- **Ground-truth**: validar contra el estado real del repo antes de proponer. No inventar archivos, dependencias ni comandos que no existan. Ante duda, preguntar — no asumir.
- Flagear de inmediato discrepancias entre lo declarado y lo real.
- **Versionar**: un cambio lógico = un commit, con mensaje descriptivo, en cuanto pase verificación. No commitear código roto.
- Comunicación: directa, concisa, sin relleno.
- Arte del Blob: se integra como sprites PNG pre-renderizados con alpha (sheets desde Blender), **no** motor 3D en el cliente.

## Cuando se defina el stack
Actualizar este archivo con: lenguaje/framework, comandos (install, run, build, test), estructura de carpetas y estado actual. Recién entonces empezar a implementar.
