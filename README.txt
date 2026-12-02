

  LC_ALL=C find . -type f -exec sed -i '' 's/bootstrap_barrio_subtheme/cityad_drupal_theme/g' {} +

  git remote set-url  --add     --push origin git@github.com:wasya-co/cityad_drupal_theme.git

  git tag -a v0.1.6 -m "Release v0.1.6 - emphasis color"
  git push origin v0.1.6
