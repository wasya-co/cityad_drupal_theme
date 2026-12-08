

  LC_ALL=C find . -type f -exec sed -i '' 's/bootstrap_barrio_subtheme/cityad_drupal_theme/g' {} +

  git remote set-url  --add     --push origin git@github.com:wasya-co/cityad_drupal_theme.git

  git tag -a v0.1.8 -m "Release v0.1.8 - bump for twostep_city_ad"
  git push origin v0.1.8
