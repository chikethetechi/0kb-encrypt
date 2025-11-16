# 0kb-encrypt[encrypt.js](https://github.com/user-attachments/files/23567989/encrypt.js)
// api/encrypt.js
import age from '@age-js/age';
export default async (req, res) => {
  const { plaintext, pubkey } = req.body;
  const cipher = await age.encrypt(pubkey, Buffer.from(plaintext));
  res.json({ cipher: cipher.toString('base64') });
};
