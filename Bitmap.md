## Handling of GDI+ Bitmap

.NET Windows Form rendering system is based on Windows GDI+ API.

### Rendering GDI+ bitmap

```csharp
System.Drawing.Bitmap bitmap = ...

protected override void OnRender(D2DGraphics g)
{
  g.DrawBitmap(bitmap, this.ClientRectangle);
}
```