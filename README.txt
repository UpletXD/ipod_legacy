iPod Classic Legacy - static web version

Upload index.html to a GitHub repository and deploy it with Vercel.

Music is stored per browser/device using IndexedDB where supported. It is not synced between devices and is not uploaded to Vercel. Older iOS Safari versions may have storage limitations; test on the iPhone 4S before relying on persistent storage.

To deploy:
1. Create a GitHub repository.
2. Upload index.html to the repository root.
3. In Vercel, import the GitHub repository.
4. Deploy with Framework Preset "Other" and no build command.
