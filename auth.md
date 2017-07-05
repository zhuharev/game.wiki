## Demo
`/auth/demo`

без параметров

возвращает токен, id, сгенерированное имя:

```json
{
  "token": "abc...",
  "id": 42,
  "full_name": "Демо #513"
}
```

## Активация

`/auth/activate?vk_token=abc...&token=bca...`

 - `vk_token` - токен, полученный после входа через ВК